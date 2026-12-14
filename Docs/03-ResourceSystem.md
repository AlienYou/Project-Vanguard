# Project Vanguard — 资源管理系统设计

- 版本：v0.2
- 状态：Draft（阶段 2.1–2.2 详细设计；未经 Unity 编译及运行验证）
- 引擎：Unity 2022.3.51f1c1；URP 14.x 规划基线
- 上游：[基础架构与启动系统](01-Architecture-and-Bootstrap.md) 第 5 节
- 决策：ADR-0002（提案）：共享底层操作及资源记录，独立租约；保留用户方案 C 的统一计数思想，修正对外共享可释放对象的风险。
- ADR-0003（提案）：场景复用 + 池级聚合持有 + 独立实例租约，统一销毁完成屏障。

## 1. 目标、非目标与交付顺序

同一规范化资源 key 在一个资源版本和一个服务会话内最多存在一个底层加载操作或一个有效资源记录；每次成功 Acquire 拥有独立可释放的 lease。支持并发业务请求（主线程交错）、取消等待、失败后重试、资源回收、诊断与有序关闭。

阶段 2.1 先完成 FakeProvider + 主线程调度 + EditMode/PlayMode 测试，建立资源生命周期；2.2 接入 AssetBundle、依赖图、实例和池级生命周期；2.3 引入加载优先级、并发限制与取消策略；2.4 引入 LRU/TTL、动态预算、完整场景切换和压力实验。实际工程先完成阶段 1.1 验收，资源设计可并行，不能将未运行结果标记 Verified。首版不实现下载、热更新、自动重试、完整缓存算法、并行线程安全调用或跨版本共享；不接入第三方框架。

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
