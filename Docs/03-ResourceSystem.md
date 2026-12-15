# Project Vanguard — 资源管理系统设计

- 版本：v0.3
- 状态：Draft（阶段 2.1–2.3 详细设计；未经 Unity 编译及运行验证）
- 引擎：Unity 2022.3.51f1c1；URP 14.x 规划基线
- 上游：[基础架构与启动系统](01-Architecture-and-Bootstrap.md) 第 5 节
- 决策：ADR-0002（提案）：共享底层操作及资源记录，独立租约；保留用户方案 C 的统一计数思想，修正对外共享可释放对象的风险。
- ADR-0003（提案）：场景复用 + 池级聚合持有 + 独立实例租约，统一销毁完成屏障。
- ADR-0004（提案）：采用 D，需求驱动动态优先级、依赖继承、可控提交点分阶段限流、后台额度与内存准入；原生加载默认不抢占。

## 1. 目标、非目标与交付顺序

同一规范化资源 key 在一个资源版本和一个服务会话内最多存在一个底层加载操作或一个有效资源记录；每次成功 Acquire 拥有独立可释放的 lease。支持并发业务请求（主线程交错）、取消等待、失败后重试、资源回收、诊断与有序关闭。

阶段 2.1 先完成 FakeProvider + 主线程调度 + EditMode/PlayMode 测试，建立资源生命周期；2.2 接入 AssetBundle、依赖图、实例和池级生命周期；2.3 引入加载优先级、依赖继承、分阶段准入与场景预加载；2.4 引入 LRU/TTL、动态预算、完整场景切换和压力实验。实际工程先完成阶段 1.1 验收，资源设计可并行，不能将未运行结果标记 Verified。首版不实现下载、热更新、自动重试、完整缓存算法、并行线程安全调用或跨版本共享；不接入第三方框架。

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
| BundleManager / AssetBundleProvider | Game.Framework | 2.2，依赖计数与 AssetBundle API；2.3 接入调度 |
| ResourceScheduler / DemandGraph / AdmissionPolicy | Game.Framework | 2.3，需求聚合、依赖传播、原生操作提交与预算 |
| SceneLoadCoordinator / PreloadScope | Game.Hotfix（使用框架接口） | 2.3，场景需求分组、预加载租约、业务就绪门槛 |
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

## 6. 业务作用域、实例和对象池（阶段 2.2）

### 6.1 ADR-0003（提案）：C+D 混合所有权

用户选择 D：场景统一持有常用资源，避免重复加载；池独立管理空闲实例；内存紧张时裁剪空闲实例；Destroy 后再释放。采纳场景复用策略，但必须以真实生命周期约束最后一个 pin。场景持有、池持有、单实例持有是不同的所有权；不要求每个对象都增加全局资产引用计数，但每个活着的依赖者必须被至少一个有效 owner 覆盖。

- SceneResourceScope：场景常用资产每个规范 key 一份 lease；临时资产可有短作用域；不同场景各自 Acquire，不能共用同一个可 Dispose 的 lease。跨场景池不得借用旧场景唯一 lease。场景预加载并发合并由 ResourceService 或 scope 自身完成；scope 不能把一个独立 lease 交给多个可释放的业务。
- InstanceLease：非池化且生命周期独立的实例独占 prefab lease；销毁请求幂等，实际销毁确认后释放。动态挂载装备、替换材质/纹理、运行时生成资源须分别追踪对应 owner；仅持有基础 prefab 不覆盖后续引入的外部资产。
- PrefabPool：每个池/规范 prefab key 聚合持有一份独立 lease（也可持有若干动态依赖 lease）；所有 checked-out、idle、pending-destroy 实例均被覆盖；借出/归还只改变池内计数，不改变资产 LeaseCount。池仍持有 lease 时，即使零实例也可根据保温策略留存；关闭或完全裁剪且无再使用计划才释放。
- 不支持任意裸对象脱离池生命周期；如需转移到其他 owner，先取得独立资源所有权、原子登记新 owner，再注销旧 owner（本阶段禁止转移，跨场景常驻池直接由应用 scope 所有）。
- 同一个 PrefabEntry 可以同时被场景、池、非池化实例持有，均为有效独立 lease；不复制 Unity asset，不因此增加 bundle owner token（每个 AssetEntry 一个 token）。

```mermaid
flowchart TD
    S[SceneResourceScope] -->|Lease 1| E[PrefabEntry]
    P[PrefabPool] -->|Lease 2| E
    I[独立 InstanceLease] -->|Lease 3| E
    P --> A[Checked-out]
    P --> B[Idle]
    P --> C[PendingDestroy]
    E -->|One BundleLease| R[Root bundle + dependency closure]
```

### 6.2 生命周期和关闭顺序

业务使用方先检查 token/generation，再 Adopt；成功才转移 lease，否则 finally 释放：

```csharp
IResourceLease<GameObject> lease = null;
try
{
    lease = await resources.AcquireAsync<GameObject>("weapon/001", token);
    if (token.IsCancellationRequested || generation != currentGeneration)
        return;
    scope.Adopt(lease);
    lease = null;
}
finally { lease?.Dispose(); }
```

池状态 Open -> Closing -> Closed（错误可诊断）；实例状态 CheckedOut <-> Idle -> PendingDestroy -> Destroyed，CheckedOut 也可以直接进入 PendingDestroy。归还时验证 poolId/instanceId/checkoutGeneration（防止迟到归还和重复归还）；不能对 pending 实例重新 Rent。PendingDestroy 仍占用资源 pin，池内 LiveCount=CheckedOut+Idle+PendingDestroy（另有 CreatingCount，防 Instantiate 同步回调重入）。创建前保证池 lease 有效并登记 CreatingCount，Instantiate 期间拒绝重入修改池；失败清理已创建对象，保留 lease 至销毁确认。SetActive 等 Unity 调用会触发业务回调，先提交内部状态，再执行外部调用；回调不能同步重入 Rent/Return/Close，统一投递命令到主线程驱动器。外部销毁由 registry 在后续 Tick 检测并修正；引用缓存不能绕过 registry。

正常场景退出：标记 closing/递增 generation -> 停止新 Spawn/Rent、取消等待、停止 gameplay -> 关闭场景所属池，销毁/等待所有实例（含借出对象；正常先回收，退出允许明确撤销借用） -> 卸载 Unity 场景并等待 AsyncOperation 完成（若依赖场景卸载完成销毁，则先发起卸载，后等待 registry 归零，禁止互相等待） -> 确认 tracked GameObject 已销毁、动态依赖已释放 -> 释放场景 lease -> 资源系统按策略回收。场景卸载不等于常驻或移出场景的实例销毁；应用级池独立管理。资源/销毁驱动器必须挂在应用级持久对象上，在退出过程中仍 Tick。取消关闭等待不代表可以放弃保护；超时报告诊断并保留 pin，不强制卸载。

### 6.3 Destroy 安全确认与 InstanceLease 参考代码

Unity 2022.3 Destroy 默认延迟到当前 Update 循环之后、渲染前执行；不能用固定 0.1 秒等经验值来判定完成。OnDestroy 只作为通知，不作为唯一释放条件：从未激活的对象可能没有 OnDestroy，回调也可能发生在其他组件清理之前。用应用级 registry 在后续主线程 Tick 观察 UnityEngine.Object 的重载 == null（不是 ReferenceEquals，也不是 ?.），确认根对象已销毁。保持子对象不脱离受管根，若允许脱离必须单独登记与 pin；销毁后移出的 VFX 等属于独立 owner。这个确认是 Unity 对象生命周期屏障，不等价于显存已立即归还或 GPU fence。

```csharp
// Game.Framework；参考核心类型，由应用级 registry 驱动；非独立完整实现。
internal sealed class InstanceLease : IDisposable
{
    private GameObject _instance;
    private IResourceLease<GameObject> _prefab;
    private bool _destroyRequested;
    private int _requestedFrame;
    public bool IsReleased => _prefab == null;

    // 构造前 Acquire；Instantiate 成功后立即登记 registry；
    // 失败时由工厂回收，若已有对象则进入同一销毁队列。
    internal InstanceLease(GameObject instance, IResourceLease<GameObject> prefab)
    {
        _instance = instance;
        _prefab = prefab;
    }

    public void Dispose()
    {
        // 仅主线程；这里 Dispose 表示请求销毁，而不是立即释放 prefab。
        if (_destroyRequested || IsReleased) return;
        _destroyRequested = true;
        _requestedFrame = Time.frameCount;
        if (_instance != null) UnityEngine.Object.Destroy(_instance);
    }

    internal void Tick()
    {
        if (IsReleased) return;
        // 兼容外部 Destroy / Scene unload，采用保守的下一帧确认。
        if (!_destroyRequested && _instance == null)
        {
            _destroyRequested = true;
            _requestedFrame = Time.frameCount;
        }
        if (!_destroyRequested || Time.frameCount == _requestedFrame) return;
        if (_instance != null) return;
        var lease = _prefab;
        _prefab = null;
        _instance = null;
        lease.Dispose();
    }
}
```

registry 持有 InstanceLease 直到 IsReleased；Dispose 后禁止使用实例；公开业务接口应有 guarded Instance getter 与 DestroyAsync/Completion，调用方可 await 实际释放，不能把 IDisposable 返回理解为同步销毁。Tick 断言主线程，场景退出期间保持驱动；释放失败交资源系统隔离记录。池化实例不使用每个实例一份 prefab lease：使用同样的销毁确认 registry，但完成时只减少 PendingDestroy，池 lease 在 CreatingCount=0 且 LiveCount=0 且关闭/淘汰时释放。不能单凭一帧已过或 OnDestroy 就释放；也不能因取消而丢弃 registry。

### 6.4 对象池与内存压力

100 个实例（10 checked-out、90 idle），先按空闲时长/容量/重建成本裁剪 idle，不销毁活跃对象。分帧销毁（预算待测）、低水位保留/高水位裁剪与滞回；90 个销毁后待确认，仍是 live=100，确认后 live=10。池仍有活跃对象，prefab lease 不释放；实例内存可降低，共享 mesh/texture/clip 仍驻留。场景 scope 若持有同一 prefab，即使池全部销毁也无法因此卸载 bundle。将场景资源分必驻/可回收/临时，按需释放可回收的场景 lease，不强制清除有效 owner。池中实例 Reset 需清理事件、异步任务、动态材质、装备、状态，动态资源的释放应基于实际解除引用和各自销毁确认。运行时材质实例等由创建者显式销毁；只销毁 GameObject 不保证所有自建资源自动清理。真实内存收益通过 Memory Profiler 验证，不承诺 RSS 或 GPU 显存立即下降。

## 7. AssetBundle 依赖系统（阶段 2.2）

### 7.1 身份、图与所有权

BundleKey=(CatalogGeneration, canonicalBundleName)，catalog 绑定平台、内容 hash/文件路径/CRC 与 manifest。版本并存需要实际引擎支持验证：不能仅靠字典 key 区分就假定两个同内部名称 bundle 可以同时加载。2.2 固定一个 catalog generation，不支持热切换。使用 AssetBundleManifest.GetDirectDependencies 构建图，DFS 三色标记校验环路、缺失依赖，生成去重的依赖优先拓扑顺序；GetAllDependencies 可辅助核对闭包，但不假设它提供所需的稳定拓扑顺序。Manifest 数据预解析后由 catalog 保存。构建时公共资源显式分包，避免相同隐式依赖被打入多个 bundle。

```mermaid
flowchart TD
    R[Monster.bundle] --> M[Material.bundle]
    R --> F[FX.bundle]
    M --> T[Texture.bundle]
    F --> T
```

沿用 2.1 的闭包 token 方案：每次 BundleLease 代表一个根 owner（例如一个 AssetEntry），其去重闭包为 [Texture, Material, FX, Monster]，每个节点 pin 一次。根节点 OwnerCount+1，其他 DependencyCount+1；另一个根 owner 使用 Texture 则其 DependencyCount 再加一。不是按边重复加，也不是按业务 LeaseCount 加。记录 tokenId、root、不可变 topo、已保留节点；每个 token Dispose 幂等。Release 逆拓扑 [Monster, FX, Material, Texture]。AssetEntry 在整个 LoadAssetAsync 和资源存活期持有 BundleLease（缓存的 AssetEntry 也持有），实际实例通过 prefab lease 间接 pin；无需额外重复加 bundle instance count。

BundleEntry = key, entryId, state(Loading/Ready/Unloading/Faulted/Quarantined), AssetBundle, shared Task, OwnerCount, DependencyCount, operation pin, error. PendingReservation 也计入 owner/dependency（Bundle 事务 pin 与业务 asset waiter 不同层），同一个 token 按唯一 ID 注册。所有账本/Unity API 主线程。先在无 await、无外部调用的事务中预留整个闭包，然后逐个依赖优先加载；保证等待某个节点时其他闭包节点不会被并发回收。每节点 EnsureLoadedAsync 先发布共享任务及状态再启动底层，Ready 立即返回，Loading 加入同一任务；加载失败只在旧 reservation 全归零且无操作时允许删除/重试，不覆盖在用记录。底层完成进入 mailbox。每次根事务失败/取消须逆序回滚预留（如果加载尚未结束，必须等待该次实际 backend 终态，不能先释放其依赖）。阶段 2.2 不将调用方 token 传给共享 backend；ResourceService 的 waiter cancellation 保持 2.1 语义。

### 7.2 BundleManager 算法与实现规格

```csharp
// 核心接口示意，实际类型位于 Game.Framework。
internal interface IBundleManager
{
    Task<BundleLease> AcquireAsync(BundleKey root);
}
internal sealed class BundleLease : IDisposable
{
    private BundleManager _owner;
    internal readonly BundleReservation Reservation;
    internal BundleLease(BundleManager owner, BundleReservation reservation)
    {
        _owner = owner;
        Reservation = reservation;
    }
    internal AssetBundle Bundle
    {
        get
        {
            var owner = _owner ?? throw new ObjectDisposedException(nameof(BundleLease));
            owner.AssertMainThread();
            return owner.GetReadyRoot(Reservation);
        }
    }
    public void Dispose()
    {
        var owner = _owner;
        if (owner == null) return;
        owner.AssertMainThread();
        _owner = null;
        owner.ReleaseReservation(Reservation);
    }
}
```

```text
AcquireAsync(root):                    // main-thread; internal provider only
  reject closing, missing graph, quarantined/unloading nodes
  topo = catalog.GetValidatedClosure(root)
  reservation = ReserveAllAtomically(topo, root, uniqueTokenId)
  // reserve validates all entries first; rollback partial reservation if fails
  try:
      for key in topo:                // dependencies before dependents
          await EnsureLoadedAsync(reservation.EntryFor(key))
      return new BundleLease(this, reservation)
  catch:
      ReleaseReservation(reservation) // ensure own awaited backend terminal
      throw                           // preserve primary + cleanup diagnostics

EnsureLoadedAsync(entry):
  Ready => completed task
  Loading => existing task
  Faulted/Quarantined/Unloading => reject
  Empty => publish Loading + shared TCS + operation pin before backend invocation
           invoke LoadFromFileAsync using verified local file path/CRC
           observe completion exactly once, post to main thread
           validate non-null Unity bundle, commit Ready or Faulted, clear operation pin
           publish terminal task; schedule eligible orphan cleanup
  // no new load until old operation/eviction terminal

ReleaseReservation(token):
  mark token released once; decrement all its reservations, assert non-negative
  queue retirement scan in reverse dependency order
  // scan after state commit; no Unity unload under bookkeeping lock
  // zero owner AND zero dependency AND no operation is necessary, not sufficient:
  // no still-loaded or unloading reverse dependent, including quarantined ones.
  // keep structural dependency guard by scanning reverse direct graph recursively
  // (direct dependents must be terminal unloaded/no loaded native handle).
  // if unloading a parent fails, quarantine it and protect entire dependency closure;
  // continue unrelated retirements, never blindly retry or unload dependencies.
  // after a parent successfully unloads, reevaluate its dependencies.
```

Use synchronous Unload(true) initially in an explicit main-thread retirement queue, preferably during safe transition or bounded number of operations per frame (single unload may still spike); if new Acquire arrives before scan, a Ready node with zero counts can be re-reserved, avoiding churn. Once Unloading begins, reject same-key acquisition (retryable) until terminal. A node blocked by reverse dependents cannot be unloaded even if counters zero; log invariant violations and quarantines. Faulted entries with no native handle and no pending operation/reservation may be removed. For quarantine retain identity/native handle when known; block affected root requests and record closure; do not assume retry safe. If a dependency itself is quarantined, keep dependents' existing pins, reject new acquire involving it. No asynchronous unload in first implementation; future UnloadAsync requires retaining structural guards until AsyncOperation completion and serializing reacquire.

### 7.3 AssetBundleProvider 连接资源系统

```csharp
// 参考流程：catalog.Resolve 验证 asset path/type，AwaitUnityAsync 在主线程完成。
// ProviderResult 接收 BundleLease.Dispose 作为唯一底层释放动作。
async Task<ProviderResult> LoadAsync(ResourceKey key)
{
    var info = _catalog.Resolve(key);
    BundleLease lease = null;
    try
    {
        lease = await _bundles.AcquireAsync(info.BundleKey);
        var req = lease.Bundle.LoadAssetAsync(info.AssetPath, info.UnityType);
        await AwaitUnityAsync(req);
        if (req.asset == null)
            throw new InvalidOperationException("Asset missing: " + key);
        var result = new ProviderResult(req.asset, lease.Dispose);
        lease = null; // ownership transferred only after constructor success
        return result;
    }
    finally { lease?.Dispose(); }
}
```

ProviderResult 实现为一次性释放凭证，release 不直接 Destroy(asset)，只放弃 asset entry 的 bundle token；清空对 asset 的托管引用。若创建请求后适配器抛错，必须等待实际请求完成或保留 pin 并隔离，不能 finally 立即释放仍在使用的 bundle；AwaitUnityAsync 对已完成和事件订阅竞争都只完成一次，取消只在上层 waiter。阶段 2.2 可用 coroutine/poll/AsyncOperation.completed + TCS（Unity 2022.3 无需 Unity 6 API），不能用 Task.Run 调用 Unity API。真实 provider 采用本地文件，无远程下载；先由构建工具输出 manifest/CRC/catalog 并校验平台与文件存在。场景 bundle 单独的 SceneProvider/SceneLease 在后续场景切换实现，本阶段只加载 prefab/普通 asset，测试场景可以内置。

### 7.4 Unload 边界及内存

Unity AssetBundle.Unload(true) 会销毁从该 bundle 加载的资产，实例化 GameObject 不直接属于 bundle，但其所引用的 mesh/material/texture 可能失效；Unload(false) 保留已加载资产但脱离原 bundle，重新加载可能重复对象。因此 2.2 仅在所有所有权/依赖/操作/结构保护均解除时受控 Unload(true)。不将 Unload(false) 用作默认缓存回收，不在每次 Release 调用 Resources.UnloadUnusedAssets。一个 asset entry 清理不保证该资产物理内存立即下降；同 bundle 其他资产仍存活时整包无法回收。所有者释放只改变资格，具体卸载时间由 retirement queue/后续策略控制。

官方参考（Unity 2022.3）：[Destroy](https://docs.unity3d.com/ja/2022.3/ScriptReference/Object.Destroy.html)、[OnDestroy](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MonoBehaviour.OnDestroy.html)、[AssetBundle 本机使用](https://docs.unity3d.com/cn/2022.3/Manual/AssetBundles-Native.html)、[GetDirectDependencies](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AssetBundleManifest.GetDirectDependencies.html)。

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
| prefab 实例和对象池（2.2） | 实例真实销毁前 pin 有效；池内实例不误释放 |
| 池 100 实例，10 借出、90 空闲 | 裁剪 90 个，销毁确认前 PendingDestroy=90；确认后 live=10；pool lease 保持 |
| 从未激活对象 Destroy / 外部 Destroy | 不依赖 OnDestroy；registry 确认后释放一次 |
| 同帧 Destroy 后请求卸载 | instance pin 保持，Unload 不发生 |
| 场景退出且应用级池仍存活 | 释放 scene lease 不影响 pool lease |
| 重复/迟到 Return、创建重入、关闭期间 Rent | 拒绝非法操作，不重复登记或释放 |
| 两个根共享依赖、菱形闭包 | 每 token 对依赖只计一次；一个根释放后共享节点仍保持 |
| Bundle 部分加载失败、同步完成、同 key 并发 | 回滚自己的 reservation；其他事务不受影响；后端加载合并 |
| 父 bundle 卸载失败 | quarantine；即使零计数也不得卸载其依赖 |
| 退役队列等待期间再次 Acquire | Ready 可重持有，退役检查重新评估；Unloading 不并行加载 |
| 实际 bundle prefab 测试 | Instantiate 后释放临时 lease，池/实例 lease 保护 Mesh/Material；销毁确认且所有 scope 释放后方可卸载 |

## 10. Codex 实现任务（2.1）

在阶段 1.1 实际 Unity 工程与测试基础上创建 Assets/Game/Contracts/Resources/ 和 Assets/Game/Framework/Resources/；实现 ResourceKey/Catalog、ResourceService、ResourceEntry、InFlightRequest、Waiter、ResourceLease、IResourceProvider/FakeProvider、主线程 mailbox/driver 及最小 eviction policy；按现有 asmdef 依赖，不引用 Hotfix。Bootstrap 注册最小资源服务生命周期，保持 Tick 至安全关闭；测试中可注入手动 pump 与可控 provider。新增测试程序集下 ResourceServiceTests，覆盖第 9 节 2.1 项目。所有测试需实际运行后报告；编辑器不可用则 Not Run。阶段出口：代码、测试报告、状态账本诊断、设计偏差。禁止在本阶段直接接入 HybridCLR、YooAsset、下载器、大型 DI 或正式缓存/Bundle 后端。

决策待用户确认：采用方案 B 的独立 lease、主线程 actor、2.1 零引用立即向 fake provider 回收；不声称当前设计已经实现。后续评审重点：Bundle 依赖 token 与资产租约不同粒度、实例生命周期、缓存及预算。

## 11. Codex 实现任务（2.2）

前置：阶段 1.1 与 2.1 的代码、测试验收。使用精确 Editor 2022.3.51f1c1。新增 Framework/Resources/Bundles 下 BundleKey、BundleCatalog、BundleDependencyGraph、BundleEntry、BundleReservation、BundleLease、BundleManager、AssetBundleProvider、UnityAsyncOperationAdapter；Framework/Resources/Instances 下 InstanceLease、InstanceRegistry、PrefabPool、销毁确认驱动；通用 ResourceScope 与业务 SceneResourceScope，明确应用级/场景级 owner。Editor 构建最小本地 bundle 测试夹具（两个根 + 菱形依赖，Prefab/Mesh/Material/Texture），不提交无关大型二进制资源；测试平台匹配。先 fake backend 单元测试图/计数/失败回滚，再 PlayMode 测试真实 Destroy、inactive、池化、场景退出、实际 bundle。必须记录真实测试、峰值与卸载耗时；未运行标 Not Run。不接入 CDN/热更/完整内存调度。第一版 retirement 每帧执行数量可配置，无实测时不宣称满足帧预算。后续 2.3 调度与 2.4 缓存/预算设计保持不变。

本次新增决策为混合所有权、池级聚合 lease、应用级销毁确认 registry、闭包原子预留和逆拓扑受控退役；属于待评审设计，不代表代码已实现。当前未发现 ProjectSettings/ProjectVersion.txt；在实际工程及测试就绪前不标 Implemented/Verified。

## 12. 资源加载调度（阶段 2.3）

### 12.1 ADR-0004：用户选择 D 的评审、目标与非目标

采纳动态优先级：按玩家实际使用时间、是否阻塞可交互流程、依赖路径决定；推迟不影响当前体验的资源。用户提出共享公共纹理提权，正确，但优先级继承是调度账本变化，不保证已开始的原生操作提速。分阶段并发限制应根据瓶颈/资源类型而不是单纯任务数量；I/O、CPU 解压、主线程集成、实例化、GPU 上传、临时内存可能同时竞争。异步不等于并行、多线程或更快。目标：降低 Time-to-Interactive (TTI)、首战就绪耗时和帧尖峰，控制峰值内存；非目标：最大化并发数、改写 Unity 内部加载线程、实现任意原生操作暂停/抢占。实际 Editor 仍待建立，所有参数为初始实验假设。

### 12.2 调度位置及对象模型

沿用 2.1 主线程 mailbox 与 2.2 BundleReservation。需求、逻辑请求、底层工作项分别建模，禁止因优先级不同而复制同一资源记录。调度器不持有业务租约，不替代 ResourceService / BundleManager 的所有权账本。所有状态修改和 Unity API 提交位于主线程，后台结果按 operationId 入队且只终结一次。Scheduler.Tick 先消费完成/取消/需求变化，再更新优先级，再做准入。Bootstrap 跨场景驱动，关闭期间持续运行。

```mermaid
flowchart TD
    A[Scene coordinator / HUD / Gameplay / Preload] --> D[Demand registry]
    D --> R[ResourceService: asset in-flight]
    R --> B[BundleManager: reserved dependency closure]
    D --> G[DemandGraph: priority inheritance]
    B --> G
    R --> G
    G --> S[ResourceScheduler: ready work queues]
    S --> U[Native open / asset load / scene load]
    S --> I[Frame-budgeted instantiate and warmup]
    S --> M[Memory admission + global cap]
    U --> Q[Completion mailbox]
    I --> Q
    Q --> R
    Q --> B
```

DemandId 唯一，含 ownerTag、scopeId/generation、base priority、可选 deadline（单调时间）、可选 estimated cost、取消状态；P0=阻塞当前交互、P1=即将使用、P2=普通、P3=预测预加载；数值越小越紧急，映射 Unity AsyncOperation.priority 时方向相反。DemandGroup 控制组内所有待处理请求，可 Promote/Demote/Cancel，不改变 asset key。公开 Contracts 可新增 LoadOptions(priority, groupId) 的 AcquireAsync overload；旧接口默认 P2；Group 由资源服务创建并管理，不暴露共享 backend cancellation。不得对单个业务 caller 直接修改整个共享 task 的优先级而丢失其他需求。Group 取消仅取消自己的 waiters；已获得 lease 由业务 scope 释放。

WorkKey=(catalog generation, stage, canonical bundle/asset id, unique operation generation)。Prefab Instantiate 不是共享 asset load；其 work key 含实例请求 ID。WorkItem 含 state WaitingDependencies/Queued/Running/Terminal、有效 priority、入队时间/sequence、cost estimate、operation ID、stage、demand contributors、依赖关系和实际任务完成信号。加载阶段沿用 2.2 先预留闭包、依赖优先，2.3 第一版不强制改为所有节点并行；允许不同根共享 ready work。只有真正可提交的 primitive work 入 ready queue；等待依赖的父事务不占 native slot，避免全部通道被等待依赖的父任务占满。临时内存可单独预留，不把它与 native slot 混为一谈。

### 12.3 Priority Inheritance 与动态调级

优先级继承（Priority Inheritance）在此指依赖工作继承阻塞它的上层需求的最高紧迫度，不是操作系统线程优先级继承。对仍需加载的每个节点：

EffectivePriority(node) = min(所有有效直接需求 priority, 所有需要该节点的上游需求 priority, 必须完成的 drain priority)。没有外部需求但底层逻辑事务已启动时，保留 drain contributor（P3 级但独立非预测任务，关闭时提高 drain 优先级），直到安全终态；不让 reservation 永久悬挂。

第一版按每个 DemandId 遍历其尚需完成的 asset / bundle 传递闭包，节点 contributor map 按 DemandId 去重，菱形路径不重复贡献；需求更新/取消时按其反向记录重新计算 min，不做不可逆的单调提权。为简单可靠，小规模可重建整张活跃需求图；生产规模可增量更新，并用 graph version 防止陈旧队列项。依赖的内存 reservation 和优先级 contribution 是独立概念；取消提权不等于释放依赖 pin。等待已就绪节点不入队，完成/失败后清除相关 contributor。共享 Texture 被 P3 商城与 P0 Boss 同时需要时取 P0，Boss 取消后回 P3（若仍存在商城需求）；Boss 已持有结果后不用继续给已完成加载提权。进行中的工作 best-effort 更新 native priority，不重新启动，不占第二份通道。

同优先级以 FIFO sequence 稳定排序；若业务提供有效 deadline，可在同级用最早 deadline、再 FIFO；不能以资源字节数作为唯一排序。P2/P3 长期等待增加 age 或在前台无积压且预算允许时分配服务额度；紧急 P0 与硬内存上限不可被 aging 绕过。2.3 不承诺持续 P0 饱和下 P3 必定有进展，报告 starvation/queue age。提升 P3 到前台后重新计算后台分类（保留真实 running slot 和原有内存预留），统计晋升导致的后台预算变化。

### 12.4 可控阶段、准入与抢占

| 阶段 | 可控点 | 2.3 策略 |
|---|---|---|
| 文件读取/校验/未来下载 | 自有 worker、分块边界（下载暂不实现） | 若有独立任务才单独限流；本地原生加载不重复创建 I/O 线程 |
| BundleOpen | AssetBundle.LoadFromFileAsync 提交/完成 | 单节点共享 work；按 stage cap + total native cap |
| AssetLoad | AssetBundle.LoadAssetAsync 提交/完成 | 依赖 bundle ready 后才提交；共享 asset work |
| 解压、反序列化、引擎集成/GPU 上传 | Unity 内部 pipeline | 不假设可独立精确限流；控制提交数量、格式、全局 backgroundLoadingPriority |
| SceneLoad/Activation | SceneManager.LoadSceneAsync（2.3 内置测试场景） | 独立阶段 cap=1，应用级协调；activation 受内存/体验门控，不持有互相等待的 gate |
| Instantiate/预热 | 自己的主线程队列 | Stopwatch 时间预算 + 每帧数量上限；一个 Instantiate 不能切开，昂贵 prefab 单项仍可超预算 |
| Bundle retirement | 2.2 回收队列 | 优先关键回收，避免与大量 Instantiate 同帧竞争；不为等待回收的工作保留 native slot |

Native cap 约束已提交且未真实终结的 primitive work，不是实际 Unity 线程数。实验起点：total=3、BundleOpen=2、AssetLoad=2、SceneLoad=1（各阶段相加仍受 total=3）；后台 P3 speculative running cap=1，至少保留 1 个总额度不供预测任务占用；若仅后台任务也不突破 cap。Drain 是已承担的清理义务，不受预测任务 admission 关闭阻塞；仍遵守实际全局 cap 与安全内存约束（其完成所需余量须在启动前保留）。可按设备等级/加载模式调整；降低 cap 时不抢占已运行，待自然完成收敛。不同阶段若共享存储带宽、CPU、内存，必须全局耦合预算，不能各自无限开槽。

Admission: dependencies ready AND stage/global slots free AND background cap/foreground reservation permit AND estimated additional peak bytes fit. Peak memory = measured/conservative accounted resident + outstanding incremental reservations (尚未体现在 resident 测量中的未来增量与临时峰值) + new incremental peak + safety margin. 共享依赖按唯一 WorkKey 只预算一次，估算不等于 bundle 文件大小；同一项已进入 resident 时转移预留，避免重复记账或漏算。先做保守闭包/场景可行性预算，防止部分加载已 pin 导致剩余工作永远无法准入；内存紧张时停止预加载、释放可回收 scope、等待退役并重算。必要任务也不能越过硬限制；若无法满足，返回明确 BudgetExceeded/触发降级或安全过渡，由业务决定，不能无限等待、不能强制卸载活跃 owner。已启动原生请求的峰值只能预估，不能保证避免 OOM。Drain 的峰值余量事前预留，异常低内存进入诊断与降级。2.4 完善预测模型与真实内存采样。

抢占策略矩阵：尚未提交的 speculative work 可降级/撤销；撤销必须同时终结其逻辑 operation、回滚 reservation，且无其他有效需求/正在等待该工作完成的事务。2.3 保守实现：已进入 2.1/2.2 backend transaction 的工作即使 waiter 全取消仍 drain 到终态，不中途撤销依赖；仅尚未形成 transaction 的预加载请求可取消出队。已提交 LoadFromFileAsync / LoadAssetAsync 无通用安全强制暂停或取消；不因进度达到某阈值就销毁请求，不提前释放 slot/pin，不重新发同 key。自有未来下载/解压 worker 才能在分块安全点协作暂停；实现前不宣称支持抢占。已开始 Instantiate 不可分割，仅阻止后续提交。不能将取消 Task 等同于原生操作结束。

### 12.5 Unity 2022.3 实际 API 边界

AsyncOperation.priority 影响尚在引擎队列的操作顺序，一旦后台线程已开始执行，再改优先级不再有效；映射 P0/P1/P2/P3 -> 100/50/0/-50 仅为候选值，不保证执行顺序或原生速度。Application.backgroundLoadingPriority 全局影响后台线程和异步加载集成时间；2022.3 文档列 Low=2ms、BelowNormal=4ms、Normal=10ms、High=50ms 每帧集成额度，不是整个帧耗时保证或每个任务额度。游戏过程中先测试 Low，加载界面仍需流畅时对比 BelowNormal/Normal，不默认 High。只由一个应用级 policy 设置并恢复原值（正常完成/异常/取消均恢复，嵌套流程用集中状态计算而非多个 await finally 互相覆盖）；不等于直接控制 Unity GPU 上传所有成本。Profiler 关注 Application.Integrate Assets in Background、主线程/工作线程 Timeline、Instantiate/Awake/OnEnable、GPU 上传与总帧时间（具体 marker 以实际版本为准）。本地测试 bundle 使用 ChunkBasedCompression (LZ4) 优先；LZMA 从文件直接加载使用内存缓存且需要全流解压，不能把压缩文件大小当常驻/临时峰值。自建 I/O/解压线程仅在自有可控数据路径有必要时引入。

官方依据：
- https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AsyncOperation-priority.html
- https://docs.unity3d.com/cn/2022.3/ScriptReference/Application-backgroundLoadingPriority.html
- https://docs.unity3d.com/cn/2022.3/Manual/AssetBundles-Cache.html
- https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AsyncOperation-allowSceneActivation.html

### 12.6 核心 C# 选择器及调度状态机

下例是可独立编写单测的 ready queue 选择算法；不是完整 scheduler。实际 Work 实现还需 operation identity、demand graph、stage/global reservation、terminal mailbox、memory accounting；第一版扫描 O(N)，量测后再换支持动态调级的 indexed heap/分桶队列。PriorityQueue 不假定 Unity 2022.3 BCL 可用。

```csharp
using System;
using System.Collections.Generic;

internal enum LoadPriority { P0, P1, P2, P3 }

internal sealed class ReadyWork
{
    public long Sequence;
    public LoadPriority EffectivePriority;
    public long Deadline = long.MaxValue;
    public bool Speculative;
    // 实际类另有 stage, peak bytes, identity 和 native submit delegate。
}

internal static class ReadySelector
{
    public static ReadyWork Pick(
        IReadOnlyList<ReadyWork> queue,
        Func<ReadyWork, bool> canAdmit)
    {
        ReadyWork best = null;
        foreach (var work in queue)
        {
            if (!canAdmit(work)) continue; // 无副作用；不占用额度
            if (best == null || Compare(work, best) < 0)
                best = work;
        }
        return best;
    }

    private static int Compare(ReadyWork a, ReadyWork b)
    {
        int p = a.EffectivePriority.CompareTo(b.EffectivePriority);
        if (p != 0) return p;
        int d = a.Deadline.CompareTo(b.Deadline);
        return d != 0 ? d : a.Sequence.CompareTo(b.Sequence);
    }
}
```

禁止由 canAdmit 改账本；选定后主线程一次原子 Reserve/Remove/MarkRunning；先发布唯一 operation ID 与 terminal TCS，再调用 provider；同步 throw 走 terminal mailbox，不能泄漏 slot。参考状态机：

```text
Tick():
  drain completion/cancel/demand events (bounded batches; never lose completion)
  recompute dirty demand graph and effective priority
  while startsThisFrame < startBudget:
      work = Pick(ready, CanAdmit)
      if work == null: break
      CommitAdmission(work)       // stage+global+speculative+memory, state=Running
      try SubmitUnityPrimitive(work) // no await while reserving
      catch error: PostTerminal(work.id, error)
  pump instantiate/retirement with frame budgets

OnPrimitiveTerminal(id, outcome):
  validate identity and Running, exactly-once
  commit Ready/Failed, free stage/global slot
  reconcile memory reservation (resident transfer or confirmed cleanup)
  publish terminal result to owning Bundle/Resource entry
  enqueue now-ready dependents; propagate failure and rollback own reservation
  // provider failure with uncertain ownership -> quarantine from 2.2
```

父 BundleManager.AcquireAsync 只 reserve 依赖闭包，不占 native slot；每节点 EnsureLoadedAsync 将真正 LoadFromFileAsync 提交交给 scheduler，LoadAssetAsync 同理。Running slot 在 Unity request.isDone/可靠 terminal 后释放，而非 waiter cancellation、进度 0.9 或 Task wrapper 提前返回。Scheduler 不 await 需要自己 Tick 的任务；完成消息必须及时消费，避免普通提交预算阻塞释放。Frame budget 采用 Stopwatch 或可注入单调时钟；Instantiate 队列先检查业务 generation、资源 lease 和 scope 状态，取消未执行请求释放其 lease，已创建对象登记 InstanceRegistry，实际销毁后才能释放。单项超预算记录并推动 prefab 拆分/预热。避免优先级较高但不可准入的任务被较低任务持续挤占其所需余量：关键任务内存/槽位预留、堵塞原因诊断；无法满足则业务降级，不做无条件 head-of-line blocking。

### 12.7 场景预加载与玩家可交互门槛

SceneLoadCoordinator 在 Hotfix，资源层只认识 DemandGroup，不认识主城/副本。流程：旧场景保有安全可恢复状态 -> 预估新旧叠加峰值及依赖闭包 -> 预加载关键共享资源（P0/P1，成功 lease 由 PreloadScope 持有）-> 加载内置测试场景 -> 激活/必要实例化/必要服务就绪 -> 原子转移 lease 给 SceneResourceScope 并允许交互 -> 后续资源 P2/P3 渐进加载 -> 安全退役旧 scope。预加载不是只有文件读取，也可只预取 bundle、资产或实例预热；分别衡量。PreloadScope 取消/预测失败须释放已获 lease，不能用 Acquire 后立即 Dispose 代替预加载（2.1 默认立即回收）。重复请求由 ResourceService 合并。所有权转移不复制可 Dispose lease；需求 group 晋升与所有权转移分开。2.3 不实现通用场景 bundle provider，沿用 2.2 约束，完整切场恢复在 2.4。

```mermaid
sequenceDiagram
    participant P as PreloadScope
    participant S as Scheduler
    participant C as SceneCoordinator
    P->>S: Predict P3 demand (budgeted)
    C->>S: Enter dungeon, promote required demands
    Note over S: Recompute inherited priorities; running work drains
    S-->>P: Asset leases
    P->>C: Transfer needed leases
    C->>C: Load/activate scene; initialize essential actors
    C->>C: GameplayReady
    C->>S: P2/P3 optional streaming
```

allowSceneActivation=false 会让进度停在 0.9、isDone=false，且可能阻塞 Unity AsyncOperation 队列（官方文档包括 UnloadSceneAsync 示例）；不要先挂起场景再等待可能排在其后的必要加载/卸载，否则死锁。2.3 默认 allowSceneActivation=true，先满足必需资产与内存门槛再提交场景，业务 GameplayReady 与 SceneActivated 分开；若未来显式挂起，激活条件只能依赖已经完成或不依赖该队列的事件；取消要允许已开始操作完成、必要时卸载新场景并恢复流程。0.9 不是取消点、也不是释放 slot 的依据。显示加载进度使用阶段权重/已完成任务估算，非实际字节百分比；单独记录 TimeToFirstFrame、TTI、FirstCombatReady。

### 12.8 性能实验及验收

参数示例：60 FPS 帧预算 16.67 ms；假设基础游戏主线程 11 ms、预留 2 ms 安全余量，额外主线程工作理论额度 3.67 ms（包括引擎集成、业务实例化/回收等，不是各自独享）。若 engine integration 约 2 ms，则自有 instantiate 等剩余约 1.67 ms；示例首测 1ms/帧加数量限制，实机 P95/P99 与 GPU/同步等待决定调参。加载界面与 gameplay 不同配置，不能凭理论加法保证帧率。对比 native cap=1/2/3/4/6，固定同资产、设备、压缩、冷/热缓存、相同场景与运行次数；记录 TTI、总加载时间、P50/P95/P99 frame time、最长帧、内存峰值、队列等待、后台进展、CPU/IO 实际指标、完成到集成及实例化耗时；重复实验，不编造收益。设备/温度及缓存状态记录。

| 测试 | 预期 |
|---|---|
| P3 Texture queued，P0 Boss 依赖它 | Texture 晋升，优先提交；不重复加载 |
| Texture 已经 Running | 只更新逻辑需求及 best-effort priority，无重启 |
| 两个需求菱形路径、取消 P0 | 每 demand 去重；恢复剩余 P3；保留 ownership |
| 三个 native slot，P3 商城占一个，进度 70% | 不强杀；剩余空闲给前台；禁止新低优先预测抢占 |
| N 个父 asset 等待同一 bundle | 父不占 native slot；依赖可被调度 |
| stage cap / total cap / background cap | 任一超限拒绝；运行中降低 cap 只自然收敛 |
| 超预算 P0、部分加载导致预算不足 | 闭包准入/明确失败降级；无无限挂起或强卸载 |
| queued speculative cancel、running cancel | 未启动可终结；已启动 drain；pin/slot 各释放一次 |
| 同步完成/throw、重复 completion、关闭 | 账本一致；mailbox 持续 pump；无负计数 |
| 长时间 P0 压力 | 记录 P3 starvation，不绕过硬预算 |
| 预加载取消/命中并晋升 | lease 归还或原子转移；无提前回收 |
| Instantiate 超预算、迟到任务 | 后续分帧、单项超时可观测；旧 generation 不提交 |
| 场景激活及取消、模拟 0.9 门控 | 不等待被自己阻塞的异步操作，保留 slot 到真实完成 |
| 真实 Unity native cap sweep | 提交可复现的测量记录，选取设备级 Pareto 最优点；未跑 Not Run |

### 12.9 Codex 实现任务（2.3）

前置：1.1/2.1/2.2 工程及测试验收。新增 Framework/Resources/Scheduling 下 DemandRegistry、DemandGroup、DemandGraph、ResourceScheduler、WorkItem、ReadySelector、AdmissionPolicy、StageBudget、FrameWorkQueue、LoadDiagnostics、BackgroundLoadingPolicy；Contracts 新增兼容原接口的 options/group 抽象；在 BundleManager/AssetBundleProvider 的 primitive 提交点接入（不在整个 Acquire 上加 semaphore）；Hotfix 增加 PreloadScope/SceneLoadCoordinator（只用内置测试场景）。测试用 fake clock/provider 手动 completion，先验收调级、计数、异常、饥饿、取消与关闭，再 PlayMode/真机比较不同 cap、压缩、集成等级。实现必须维护 2.1/2.2 所有权和销毁屏障。未实现下载、独立原生解压控制、硬抢占、动态预算完整模型，不提前接入第三方框架。

状态：阶段 2.3 设计稿；用户选择 D；具体 P0–P3、cap、后台预留、drain、主线程扫描和 LZ4 本地测试为提出的初始工程决策，待评审及实测调整。当前未发现 ProjectSettings/ProjectVersion.txt，不声称 Unity 已编译/运行。下一阶段 2.4 重点：Bundle 级释放收益、缓存淘汰、场景切换峰值、内存准入和压力应对。
