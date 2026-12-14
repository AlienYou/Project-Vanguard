# Project Vanguard — 资源管理系统设计

- 版本：v0.1
- 状态：Draft（阶段 2.1 详细设计；未经 Unity 编译及运行验证）
- 引擎：Unity 2022.3.51f1c1；URP 14.x 规划基线
- 上游：[基础架构与启动系统](01-Architecture-and-Bootstrap.md) 第 5 节
- 决策：ADR-0002（提案）：共享底层操作及资源记录，独立租约；保留用户方案 C 的统一计数思想，修正对外共享可释放对象的风险。

## 1. 目标、非目标与交付顺序

同一规范化资源 key 在一个资源版本和一个服务会话内最多存在一个底层加载操作或一个有效资源记录；每次成功 Acquire 拥有独立可释放的 lease。支持并发业务请求（主线程交错）、取消等待、失败后重试、资源回收、诊断与有序关闭。

阶段 2.1 先完成 FakeProvider + 主线程调度 + EditMode/PlayMode 测试，建立资源生命周期；2.2 接入 AssetBundle 和依赖图；2.3 引入加载优先级、并发限制与取消策略；2.4 引入 LRU/TTL、动态预算、场景作用域和压力实验。实际工程先完成阶段 1.1 验收，资源设计可并行，不能将未运行结果标记 Verified。首版不实现下载、热更新、自动重试、完整缓存算法、并行线程安全调用或跨版本共享；不接入第三方框架。

## 2. 架构与依赖

```mermaid
flowchart TD
    A[装备 UI / 战斗 / 场景] -->|AcquireAsync| S[IResourceService]
    A -->|持有| L[独立 IResourceLease]
    S -. 由其实现 .-> R[ResourceService]
    R --> E[ResourceEntry 表]
    E --> F[In-flight Request / 独立 Waiters]
    L -. 释放对应 entry .-> E
    E --> C[Eviction / Cache Policy]
    R --> P[IResourceProvider]
    P --> M[FakeProvider 2.1]
    P --> B[AssetBundleProvider 2.2]
    B --> D[BundleManager / Manifest]
```

| 模块 | 所在程序集 | 职责 |
|---|---|---|
| IResourceService、IResourceLease | Game.Contracts | 稳定接口；不引用 UnityEngine（泛型 class 约束） |
| ResourceService、ResourceEntry、InFlightRequest、Waiter | Game.Framework | 唯一所有权账本、请求合并、取消仲裁、清理 |
| ResourceLease 实现 | Game.Framework | 每次成功获取的独立释放凭证 |
| IResourceProvider、ProviderResult、FakeProvider | Game.Framework | 加载/释放底层所有权，FakeProvider 可控完成/失败 |
| BundleManager / AssetBundleProvider | Game.Framework | 2.2，依赖计数与 AssetBundle API |
| ResourceScope | Game.Hotfix（或框架通用作用域） | 业务代号、取消、持有租约，退出后禁止提交旧结果 |
| GameBootstrap | Game.Bootstrap | 组合根创建并注入服务，先业务 Stop 再资源 Shutdown |

第一版不为内部每个类型创建接口。ResourceHandle 在本工程专指 ResourceEntry（internal），不是对外可共享 Dispose 的对象。外部只得到 IResourceLease。资源对象 UnityEngine.Object 可共享，不等于业务可以 Destroy 或修改所有者共享的资产。Contracts 使用 class 泛型避免新增 UnityEngine 程序集依赖；真实 Provider 校验合法 Unity Object 类型，FakeProvider 可使用普通 CLR 对象；跨热更新泛型/裁剪兼容待 HybridCLR 阶段验证。

## 3. 资源身份与计数

ResourceKey = (CatalogGeneration, canonicalAssetId, canonicalTypeId)。规范化由固定 catalog 完成，路径别名/地址映射到唯一 asset ID；同一资产使用约定的规范类型，不支持通过随意泛型类型或子资源别名制造重复记录；不匹配的 T 在注册 waiter 前拒绝。CatalogGeneration 固定在会话或资源作用域中，不随更新中途改变；新版本可能需要并存，不能跨版本错误共享。阶段 2.1 fake catalog 使用固定版本与明确类型映射。

ResourceEntry 具有不可变的 EntryId、Key；State = Loading / Ready / Evicting / Faulted / Released（终态可从索引移除），持有 ProviderResult、LeaseCount、Waiters、LastAccessTick；InFlightRequest 含唯一 OperationId、后端 Task、独立等待者集合，必要时持有独立的 provider cancellation token（2.1 不取消实际 backend）。

| 计数 | 含义 | 增减规则 |
|---|---|---|
| PendingWaiterCount | 尚未被仲裁的逻辑请求数 | 注册 +1，成功/取消/失败终结 -1 |
| LeaseCount | 已授予且未释放的所有权数量 | Grant +1；对应 lease 首次 Dispose -1 |
| ProviderPin | 正在进行或已得到的底层所有权 | provider 开始至结果释放的内部约束，不由业务修改 |
| BundleOwnerCount | bundle 上有效资产记录/直接请求持有的 bundle token 数 | 2.2，按 token 计而非业务 lease 数 |
| BundleDependencyCount | 依赖者持有的依赖 token 数 | 2.2，按确定的依赖边/闭包规则增减 |

所有计数非负。Acquire 调用尚未完成时不能直接增加 LeaseCount；等待者有独立状态。Grant 是一个原子主线程事务：移除 Pending、增加 LeaseCount、将 lease 交给 Task。Task 已完成但业务尚未恢复执行期间租约已经生效，不能被淘汰。零引用只意味着候选；必须满足无 waiter、无进行中的加载、无外部持有者、策略允许。任何可用资源的引用计数不得依赖 GC finalizer。

## 4. 并发模型与 API

主线程 Actor 模型：所有字典、状态、计数、Grant、Release、Unity API、provider 生命周期变更只在 Unity 主线程串行执行。这里的并发指多个业务异步请求交错，不是多个线程同时修改 Dictionary。公开 Acquire、Asset getter、Dispose、Shutdown 只允许主线程，错误线程明确拒绝；取消令牌允许在任意线程触发，其回调只能向 thread-safe mailbox 投递 (EntryId, WaiterId)，绝不能直接修改资源或等待主线程。完成事件也投递 mailbox，哪怕 provider 同步完成；不在持锁或未提交内部状态期间调用外部代码。使用 ConcurrentQueue + 主线程 Tick/PlayerLoop 驱动；Tick 在资源服务关闭期间继续泵送直到完成。每个工作项异常必须可观测；禁止 async void（Unity 适配入口除外，须捕获异常）。TCS 使用 RunContinuationsAsynchronously 以避免同步执行用户 continuation；不保证用户在 ConfigureAwait(false) 后仍位于主线程，API 明确约束。

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Game.Contracts
{
    public interface IResourceLease<out T> : IDisposable where T : class
    {
        T Asset { get; } // Dispose 后抛 ObjectDisposedException
    }

    public interface IResourceService
    {
        Task<IResourceLease<T>> AcquireAsync<T>(
            string address, CancellationToken token = default)
            where T : class;
    }
}
```

内部租约参考（依赖具体 ResourceService；设计代码，非独立可编译实现）：

```csharp
internal sealed class ResourceLease<T> : IResourceLease<T> where T : class
{
    private ResourceService _owner;
    private readonly ResourceEntry _entry;
    private T _asset;

    internal ResourceLease(ResourceService owner, ResourceEntry entry, T asset)
    {
        _owner = owner;
        _entry = entry;
        _asset = asset;
    }

    public T Asset
    {
        get
        {
            var owner = _owner ?? throw new ObjectDisposedException(nameof(ResourceLease<T>));
            owner.AssertMainThread();
            return _asset;
        }
    }

    public void Dispose()
    {
        var owner = _owner;
        if (owner == null) return;
        owner.AssertMainThread();
        _owner = null;
        _asset = null;
        owner.Release(_entry); // 仅账本操作；回收错误由服务记录/隔离
    }
}
```

Lease 为 sealed class，不采用裸可复制的 mutable struct。多个变量引用同一 lease 仍只有一份所有权；需要独立生命周期必须再次 Acquire。Dispose 幂等不代表任意线程安全。禁止缓存 Asset 超出租约生命周期；租约无法阻止调用方保存裸 Unity 对象，依赖规范、测试、诊断及封装。第一版不对象池化 lease，防止 ABA（旧引用误释放复用对象）。

## 5. In-flight Request 与线性化规则

```mermaid
sequenceDiagram
    participant A as Equipment UI
    participant B as Combat
    participant R as ResourceService
    participant P as Provider
    A->>R: Acquire(weapon, tokenA)
    R->>P: Start one load
    B->>R: Acquire(weapon, tokenB)
    Note over R: Pending=2, Lease=0
    A->>R: Cancel A
    Note over R: Pending=1, Lease=0
    P-->>R: Completion
    R-->>B: Lease B
    Note over R: Pending=0, Lease=1
    B->>R: Dispose Lease B
    Note over R: Pending=0, Lease=0
    R->>P: Evict/release if policy permits
```

线性化（一次操作在账本上生效的时刻）由主线程决定。取消仅取消等待，已经授予的 lease 不因请求 token 后续取消而自动释放。完成时在 Grant 前读取 token.IsCancellationRequested；如果取消已经被观测则取消优先。取消与 Grant 检查竞争时，以主线程的终结决定为准：可能返回有效 lease，业务 await 后检查 token/generation 并 Dispose。不得承诺取消后 Task 必定 canceled。所有终态仅能发生一次。token 注册回调只能投递，不访问 entry 对象内部；Waiter 使用唯一 ID，迟到消息通过 EntryId+WaiterId 校验后丢弃；注册资源每次终结 Dispose（回调只入队，不阻塞等待主线程）。如注册时 token 已取消，回调可能同步执行，故先发布 waiter；注册过程中不能直接驱动 mailbox。

### 核心算法（明确为伪代码，由 Codex 翻译为 C# 并测试）

```text
Acquire<T>(address, token):
  AssertMainThread; reject closing
  if token cancelled: return canceled task
  key = catalog.ResolveAndValidate<T>(address)
  if indexed entry Ready:
      if token cancelled: return canceled task
      return completed task(GrantLease(entry))
  if indexed entry Evicting:
      reject retryable busy (2.1 同步释放正常不会暴露此状态)
  if absent:
      create Loading entry with fresh EntryId and OperationId
      insert index BEFORE registering waiter or starting provider
      isNew = true
  create waiter with TCS(RunContinuationsAsynchronously)
  add waiter to entry; register cancellation posting identity to mailbox
  if isNew:
      start backend exactly once; catch synchronous throw and post failure
      observe backend Task; post completion(success/result/error)
      never pass caller token to shared backend
  return waiter.Task

CancelWaiter(entryId, waiterId):
  resolve matching entry/waiter; ignore absent or terminal
  remove waiter, dispose registration, complete TCS canceled
  if last waiter removed while Loading:
      keep entry in index until backend terminal
      2.1: do NOT abort backend; new caller can join

OnBackendComplete(entryId, operationId, result/error):
  validate identity and Loading state
  duplicate terminal notification ignored (provider guarantees exactly one result)
  if failure or invalid result:
      reclaim any returned provider ownership
      clear in-flight, remove entry or quarantine on release failure
      terminate all pending waiters (canceled if token signaled, otherwise fault)
      permit later Acquire to create fresh entry unless quarantined
  else:
      attach ProviderResult; set Ready; clear in-flight
      for each pending waiter:
          remove waiter and dispose registration
          if token canceled OR service closing: complete canceled
          else: validate typed result, grant independent lease, increment LeaseCount
                publish TCS result only AFTER ledger update
      if no lease: EvaluateEviction(entry)

Release(entry):
  AssertMainThread; validate same live entry identity, assert count > 0
  decrement exactly once; update diagnostics
  if count == 0: EvaluateEviction(entry)

EvaluateEviction(entry):
  if Ready AND no lease AND no pending AND not loading AND policy allows:
      mark Evicting before calling provider
      release provider ownership (2.1 synchronous, no reentrant service calls)
      on success mark Released; remove only matching entry from index
      on failure quarantine entry, log; do not allow new load for same key
```

ProviderResult owns backend pin; provider contract must release partial state on load error, never return null for success, no unobserved exceptions. FakeProvider supports synchronous completion/throw, manually gated asynchronous completion, fault/null/wrong type; result validation before grants, invalid result follows failure branch. For 2.1 provider Release synchronous, expected nonthrowing; injected release failure quarantines and blocks same-key load, reports shutdown failure; no blind retries/double release. Future asynchronous eviction uses Evicting state to serialize new acquisition until release outcome. Completion events from stale/duplicate operations must not release already-transferred result twice; if future version allows detached operations, track each operation's own ownership and dispose exactly once. 2.1 never replaces a Loading entry before terminal and each provider operation has one completion event.

## 6. 业务生命周期与实例

```csharp
// Game.Hotfix：调用范例；所有调用位于 Unity 主线程。
IResourceLease<GameObject> lease = null;
try
{
    lease = await resources.AcquireAsync<GameObject>("weapon/001", token);
    if (token.IsCancellationRequested || generation != currentGeneration)
        return;
    scope.Adopt(lease); // 成功转移；失败则未转移，调用方仍负责 Dispose
    lease = null;
}
finally
{
    lease?.Dispose();
}
```

ResourceScope 在业务退出时先标记 closing/增加 generation、取消等待，再销毁实例和释放租约；Adopt 拒绝已关闭的 scope；任何跨 await 的旧结果均不可提交。业务调用要捕获 OperationCanceledException，并根据实际异常决定是否重试；底层不感知副本状态。Prefab 资产与 Instantiate 生成的实例是不同生命周期：实例仍可能使用材质、纹理、网格。实例系统必须持有独立的 prefab lease，直到真实销毁完成（Destroy 延迟，不能仅调用 Destroy 就在同一时刻释放可能触发 Bundle.Unload(true) 的最后租约）；池中 inactive 实例也需 pin。首版用纯资产租约测试；实例 scope 与销毁确认在 2.2/2.4 实现，不能假定已实现。

## 7. AssetBundle 设计（2.2 预留）

AssetEntry 持有一个 BundleLease 或等价 ProviderResult；多个业务租约共享该 pin。一个 bundle 内多个 AssetEntry 可分别 pin。BundleManager 加载根 bundle 及 manifest 依赖，依赖必须在 LoadAsset 前就绪；使用规范化且去重的传递依赖闭包，每次根 bundle owner token pin 闭包中每个 bundle 一次，逆拓扑释放（依赖者先、依赖后）；同一个 token 不因菱形依赖重复 pin。闭包规则与未来直接边计数方案互斥，不能混用；此方案的 BundleOwnerCount/DependencyCount 按 token 角色分别记账。校验 manifest 缺失/环路，失败回滚已获 token；底层 bundle 加载也需独立 in-flight 合并与 waiter 管理。正在加载的 asset/bundle 具有 pin，不能被回收。

Unity AssetBundleRequest 没有通用取消加载接口；取消等待与真实结束分开。Bundle.Unload(false) 释放 bundle 容器相关内容而保留已加载对象，之后重新加载可能造成重复对象；Unload(true) 会销毁加载对象，必须确保无活跃依赖及实例/租约。项目初始策略：不将 Unload(false) 当作常规资产回收；仅当整个 bundle 的所有 owner/dependency/loading/instance pin 都清零才允许受控 Unload(true)。AssetEntry eviction 只是放弃框架引用及 bundle token，不保证单个 asset native memory 或 RSS 立即下降。实际内存以真机 Memory Profiler/Profiler 测量。Resources.UnloadUnusedAssets 不作为每次 Release 的默认行为。

参考：[Unity 2022.3 AssetBundle 本机使用](https://docs.unity3d.com/cn/2022.3/Manual/AssetBundles-Native.html)、[AssetBundle 故障排除](https://docs.unity3d.com/cn/2022.3/Manual/AssetBundles-Troubleshooting.html)。

## 8. 缓存与关闭

2.1 默认策略：Ready + 零 lease + 零 waiter 时立即请求 ProviderResult 释放（FakeProvider 可计数验证）；Loading 无等待者时等结束后回收；不伪称已释放 Unity 原生内存。2.4 替换 IEvictionPolicy：零引用 entry 进入闲置缓存，按 TTL/LRU/频率、重载成本、bundle 共享关系与动态预算决策，非零引用不可强制清除。重新 Acquire 缓存命中建立新的 lease。记录 LastAccessTick 使用单调时间源，测试可注入。

ShutdownAsync：拒绝新 Acquire，取消全部 pending waiters，保持 mailbox 驱动；等待所有后端操作终结并回收迟到结果；上游业务必须先释放所有租约，再回收缓存和关闭 provider。若 active leases 未清零，报告持有者诊断并保持服务可 Release/继续清理，不强制卸载；等待永久不完成的 provider 属于超时诊断/未完成关闭，不伪造 Stopped，不强制销毁。Shutdown 的状态与任务幂等由服务实现，BootstrapSession 应观察关闭失败；清理失败隔离并报告。

## 9. 诊断、预算及验收

每个 operation/entry/lease 记录可选 ID、key、状态、耗时、owner 标签（调试模式）、acquire/grant/cancel/fault/release 数、共享命中、cache 命中、峰值 waiter/lease 数、后端加载次数、重复 Dispose 计数及异常；发布汇总而非每帧日志。性能预算先收集目标设备 P50/P95、GC.Alloc、主线程 Tick 耗时、加载/场景切换内存峰值，不虚构阈值。TCS、Waiter、Lease 会分配托管对象；先量化再考虑池化或自定义 awaitable。日志不得持有已释放资产或 lease。

| 测试 | 预期 |
|---|---|
| 同 key 100 个请求（主线程交错） | backend start=1；100 独立 lease；同一资产；全部释放后 provider release=1 |
| A/B 同 key，A 取消 | A canceled，B 成功；加载不取消，B 独立释放 |
| A/B 全取消，底层迟到完成 | 不授予 lease，结束后 release=1 |
| 全取消后 C 在完成前请求 | C 加入已有操作，不重复加载 |
| A 重复 Dispose | 只减 1；B 仍可访问；A.Asset 抛错 |
| 同一 lease 被两个变量引用 | 仍是一个所有权，不增加引用计数 |
| 完成与取消竞争（两种队列顺序及同步注册） | 单一终态、无负计数、无泄漏；已授予由业务释放 |
| 同步完成/同步 throw | waiter 先注册；完成事件不重入；失败可重试 |
| 失败、null、错误类型 | 所有有效 waiter fault；失败 entry 清除，部分资源回收 |
| 错误线程调用 | 明确拒绝；后台 token cancel 仅投递，不调用 Unity |
| stale waiter 消息与重新加载 | 旧 ID 不影响新 entry |
| Grant 后业务尚未续执行 | lease pin 保持，不可淘汰 |
| shutdown 中迟到结果 | 不授予新租约；回收一次；关闭前保持 Tick |
| shutdown 有持有者/卡住后端 | 可诊断，不强制释放、不假报完成 |
| provider release 抛出 | 隔离，拒绝同 key 继续加载，报告失败 |
| bundle 菱形依赖/部分失败（2.2） | 同 token 去重；失败逆序回滚；共享依赖仍有效 |
| prefab 实例和对象池（2.2/2.4） | 实例真实销毁前 pin 有效；池内实例不误释放 |

## 10. Codex 实现任务

在阶段 1.1 实际 Unity 工程与测试基础上创建 Assets/Game/Contracts/Resources/ 和 Assets/Game/Framework/Resources/；实现 ResourceKey/Catalog、ResourceService、ResourceEntry、InFlightRequest、Waiter、ResourceLease、IResourceProvider/FakeProvider、主线程 mailbox/driver 及最小 eviction policy；按现有 asmdef 依赖，不引用 Hotfix。Bootstrap 注册最小资源服务生命周期，保持 Tick 至安全关闭；测试中可注入手动 pump 与可控 provider。新增测试程序集下 ResourceServiceTests，覆盖第 9 节 2.1 项目。所有测试需实际运行后报告；编辑器不可用则 Not Run。阶段出口：代码、测试报告、状态账本诊断、设计偏差。禁止在本阶段直接接入 HybridCLR、YooAsset、下载器、大型 DI 或正式缓存/Bundle 后端。

决策待用户确认：采用方案 B 的独立 lease、主线程 actor、2.1 零引用立即向 fake provider 回收；不声称当前设计已经实现。后续评审重点：Bundle 依赖 token 与资产租约不同粒度、实例生命周期、缓存及预算。
