# Project Vanguard — 第一阶段：客户端基础架构与启动系统

- 版本：v0.3
- 状态：Draft（阶段 1.1 实现规格，未运行验证）
- 建议仓库路径：`Docs/01-Architecture-and-Bootstrap.md`
- 目标：为移动端第三人称 ARPG 建立可演进的客户端基础架构。

## 1. 范围与约束

本阶段建立程序集边界、启动入口、初始化流水线、业务入口契约及异步生命周期规则。暂不接入实际 HybridCLR、AssetBundle、网络同步、完整 DI 容器和渲染扩展。引擎版本锁定为 Unity 2022.3.51f1c1（中国版），URP 14.x 为规划基线，具体包版本以实际工程锁文件为准。HybridCLR 及 IL2CPP 构建兼容性在接入时针对该精确版本验证。

## 2. 架构评审与决策（ADR-0001）

用户选择 B：Hotfix 单向依赖 Framework，异步返回资源结果。该方案合理，基础组件无需认识具体业务。建议在热更新跨域入口、资源服务等稳定边界采用 D（接口依赖倒置），而不是为所有类创建接口。Framework 可以依赖公共契约和必要的底层库；内聚不等于零外部依赖。

AOT 直接引用 Hotfix 的具体类型，会造成编译/构建边界倒置，并可能形成循环程序集依赖或使原生包与业务版本绑定。运行时引用保留与内存泄漏是另一个问题：事件订阅、静态字段、未完成任务可能延长对象生命周期，但解除引用并不意味着已加载的程序集可卸载。不得将热更新设计建立在程序集可随时卸载的假设上。

```mermaid
flowchart TD
    B[Bootstrap AOT] --> F[Framework AOT]
    B --> C[Contracts AOT]
    F --> C
    H[Hotfix] --> C
    H --> F
    H --> P[Presentation AOT]
    P --> C
    B -. 运行时加载并调用 IGameEntry .-> H
```

实线表示允许的编译依赖，不要求每条边都实际存在；虚线表示运行时调用。V0.1 使用编辑器内编译的 Hotfix 模拟入口，生产版本不得让 Bootstrap 直接编译引用 Hotfix。Presentation 是否拆分可更新部分后续决定。

| 程序集 | 职责 | 禁止事项 |
|---|---|---|
| Game.Contracts | 稳定接口、跨域数据契约 | 引用具体业务或 Framework 实现 |
| Game.Framework | 资源、日志、基础服务 | 调用 DungeonManager 等业务对象 |
| Game.Bootstrap | 组合根、初始化顺序、入口加载 | 编译依赖 Hotfix |
| Game.Hotfix | 游戏业务、战斗、UI 流程 | 将业务反向塞进 Framework |
| Game.Presentation | 动画、特效、渲染适配 | 持有业务全局状态或直接操作启动流程 |

## 3. 启动流程

```mermaid
sequenceDiagram
    participant U as Unity
    participant B as GameBootstrap
    participant S as StartupPipeline
    participant L as EntryLoader
    participant E as IGameEntry
    U->>B: Start
    B->>S: InitializeAsync(token)
    S-->>B: 基础服务就绪
    B->>L: LoadAsync(token)
    L-->>B: IGameEntry
    B->>E: StartAsync(token)
    E-->>B: 业务就绪
    U->>B: 显式 ShutdownAsync / OnDestroy 兜底
    B->>B: Cancel + 等待启动结束
    B->>E: StopAsync()
    B->>S: 逆序清理服务
```

状态：Created → Initializing → Running；自然启动失败完成回滚后进入 Failed，停止请求进入 Stopping，清理成功后进入 Stopped，清理失败进入 Failed。每次启动拥有独立 CancellationTokenSource；启动失败自动回滚，清理包含部分初始化失败的步骤。Stop 复用同一个 Task，不允许同一会话二次启动，不允许在初始化/清理内部等待会话自己的 Start/Stop。第一版不实现自动重试、并发重启或强制超时。

## 4. 核心接口与参考实现

下列代码为设计参考，尚未经过 Unity 编译或运行验证。每个类型按所在程序集分别保存。调用与 Unity 对象操作限定在主线程，异步实现不得隐式将 Unity API 调用切换到工作线程。

### Game.Contracts

```csharp
using System.Threading;
using System.Threading.Tasks;

namespace Game.Contracts
{
    public interface IGameEntry
    {
        Task StartAsync(CancellationToken token);
        // 必须支持部分初始化失败后的清理，并保持幂等。
        Task StopAsync();
    }

    public interface IGameEntryLoader
    {
        Task<IGameEntry> LoadAsync(CancellationToken token);
    }
}
```

### Game.Bootstrap：StartupPipeline

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Game.Bootstrap
{
    public interface IStartupStep
    {
        Task InitializeAsync(CancellationToken token);
        Task ShutdownAsync();
    }

    public sealed class StartupPipeline
    {
        private readonly IReadOnlyList<IStartupStep> _steps;
        private readonly Stack<IStartupStep> _entered = new();
        public StartupPipeline(IReadOnlyList<IStartupStep> steps)
            => _steps = new List<IStartupStep>(steps ?? throw new ArgumentNullException(nameof(steps)));
        // 单次使用，由 BootstrapSession 独占；初始化与清理不得并行。

        public async Task InitializeAsync(CancellationToken token)
        {
            foreach (var step in _steps)
            {
                token.ThrowIfCancellationRequested();
                _entered.Push(step); // 即使部分初始化失败也要清理
                await step.InitializeAsync(token);
                token.ThrowIfCancellationRequested();
            }
        }

        public async Task ShutdownAsync()
        {
            var errors = new List<Exception>();
            while (_entered.Count > 0)
            {
                try { await _entered.Pop().ShutdownAsync(); }
                catch (Exception ex) { errors.Add(ex); }
            }
            if (errors.Count > 0) throw new AggregateException(errors);
        }
    }
}
```

### Game.Bootstrap：BootstrapSession（核心生命周期）

以下参考实现是主线程、单次会话模型。公共 Start/Stop 入口先发布 Task，再调用异步核心；失败时主动回滚，Stop 等待启动结束，复用同一清理结果。不得在初始化步骤、入口、清理步骤或取消回调内部 await 本会话的 Start/Stop（否则形成自等待）；这些组件只能响应 token 或向外发出退出请求。

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Game.Contracts;

namespace Game.Bootstrap
{
    public enum BootstrapState
    {
        Created, Initializing, Running, Stopping, Stopped, Failed
    }

    public sealed class BootstrapSession
    {
        private readonly StartupPipeline _pipeline;
        private readonly IGameEntryLoader _loader;
        private readonly CancellationTokenSource _cts = new();
        private readonly int _mainThread = Thread.CurrentThread.ManagedThreadId;
        private IGameEntry _entry;
        private Task _startup;
        private Task _shutdown;
        private Task _cleanup;
        private bool _disposed;

        public BootstrapState State { get; private set; } = BootstrapState.Created;

        public BootstrapSession(StartupPipeline pipeline, IGameEntryLoader loader)
        {
            _pipeline = pipeline ?? throw new ArgumentNullException(nameof(pipeline));
            _loader = loader ?? throw new ArgumentNullException(nameof(loader));
        }

        private void AssertMainThread()
        {
            if (Thread.CurrentThread.ManagedThreadId != _mainThread)
                throw new InvalidOperationException("Bootstrap requires main thread");
        }

        public Task StartAsync()
        {
            AssertMainThread();
            if (_startup != null || State != BootstrapState.Created)
                throw new InvalidOperationException("Session is single-use");
            var done = NewCompletion();
            _startup = done.Task;
            State = BootstrapState.Initializing;
            _ = RunStartAsync(done);
            return _startup;
        }

        public Task StopAsync()
        {
            AssertMainThread();
            if (_shutdown != null) return _shutdown;
            var done = NewCompletion();
            _shutdown = done.Task;
            State = BootstrapState.Stopping;
            _ = RunStopAsync(done);
            return _shutdown;
        }

        private static TaskCompletionSource<bool> NewCompletion()
            => new(TaskCreationOptions.RunContinuationsAsynchronously);

        private async Task RunStartAsync(TaskCompletionSource<bool> done)
        {
            var token = _cts.Token;
            try
            {
                await _pipeline.InitializeAsync(token);
                token.ThrowIfCancellationRequested();
                _entry = await _loader.LoadAsync(token);
                if (_entry == null)
                    throw new InvalidOperationException("Missing game entry");
                token.ThrowIfCancellationRequested();
                await _entry.StartAsync(token);
                token.ThrowIfCancellationRequested();
                State = BootstrapState.Running;
                done.TrySetResult(true);
            }
            catch (Exception startError)
            {
                Exception error = startError;
                try { await CleanupOnceAsync(); }
                catch (Exception cleanupError)
                {
                    error = new AggregateException(startError, cleanupError);
                }

                // Stop 已发布时由 Stop 持有最终状态和 CTS 释放责任，
                // 避免在 Cancel 的同步回调内部 Dispose。
                if (_shutdown == null)
                {
                    State = BootstrapState.Failed;
                    DisposeSource();
                }

                if (error is OperationCanceledException && token.IsCancellationRequested)
                    done.TrySetCanceled();
                else
                    done.TrySetException(error);
            }
        }

        private async Task RunStopAsync(TaskCompletionSource<bool> done)
        {
            var errors = new List<Exception>();
            try
            {
                if (!_disposed) _cts.Cancel();
            }
            catch (Exception ex) { errors.Add(ex); }

            if (_startup != null)
            {
                try { await _startup; }
                catch (Exception) { /* 启动异常由 Start 调用者观察 */ }
            }

            try { await CleanupOnceAsync(); }
            catch (Exception ex) { errors.Add(ex); }

            DisposeSource();
            State = errors.Count == 0 ? BootstrapState.Stopped : BootstrapState.Failed;
            if (errors.Count == 0) done.TrySetResult(true);
            else done.TrySetException(new AggregateException(errors));
        }

        private Task CleanupOnceAsync()
        {
            // 仅 Start 失败或等待 Start 结束后的 Stop 调用，无并行清理。
            return _cleanup ??= CleanupCoreAsync();
        }

        private async Task CleanupCoreAsync()
        {
            var errors = new List<Exception>();
            var entry = _entry;
            _entry = null;
            if (entry != null)
            {
                try { await entry.StopAsync(); }
                catch (Exception ex) { errors.Add(ex); }
            }

            try { await _pipeline.ShutdownAsync(); }
            catch (Exception ex) { errors.Add(ex); }
            if (errors.Count > 0) throw new AggregateException(errors);
        }

        private void DisposeSource()
        {
            if (_disposed) return;
            _cts.Dispose();
            _disposed = true;
        }
    }
}
```

约束：会话构造、Start/Stop 以及所有 Unity API 调用均在 Unity 主线程。不得从工作线程访问会话；不在会话内使用 ConfigureAwait(false)。CancellationToken 只表达协作取消，不能强制终止不响应 token 的操作。初始化步骤和入口应尽量快速响应取消；若底层永久阻塞，本版不能保证完成 Stop。清理失败会聚合上报，不重试可能已部分释放的步骤。业务正常退出应显式 await StopAsync，不依赖进程销毁。

### GameBootstrap：Unity 适配器（实现要求）

GameBootstrap 是挂载在 Bootstrap.unity 根节点的 MonoBehaviour，仅负责 Unity 生命周期适配和组合根。应用级会话跨主城、副本场景保持；根节点使用 DontDestroyOnLoad，重复实例在 Awake 被拒绝并销毁，且重复实例不得停止合法会话。静态实例由 SubsystemRegistration 重置以覆盖关闭 Domain Reload 的编辑器配置。Start 中创建会话并 await StartAsync，分别观察取消和其他异常；正常退出提供 ShutdownAsync，OnDestroy 只发起并观察 Stop，不保证 Unity 等待它结束。OnDestroy 时先标记对象失效，异步续体不访问已销毁对象或场景。

- IGameEntryLoader：第一版只在 Editor 使用已编译的 Game.Hotfix 模拟入口；Bootstrap 不引用 Game.Hotfix asmdef。按明确的程序集名 Game.Hotfix 和全限定类型名 Game.Hotfix.DemoGameEntry 反射定位，校验 IGameEntry、公共无参构造及非抽象类型，找不到则报错，不扫描所有类型、不静默回退。未来由真实 HybridCLR loader 替换。编辑器模拟通过不代表热更新或 IL2CPP 可用。
- DemoGameEntry：只记录 Start/Stop，支持部分初始化后的幂等 Stop；不实现具体战斗或主城。
- 初始化步骤：日志与模拟资源服务两步，允许可控延迟/失败以验证顺序；不把 Task.Delay 误作实际资源加载，不提前接入第三方插件。
- 组合根（Composition Root）：唯一创建和连接具体实现的地方。第一版使用构造函数传参或显式工厂，不引入全局 ServiceRegistry 或 DI 容器。资源接口和真实服务注入在第二阶段增加。
- IGameEntryLoader 若在抛出前已持有部分资源，必须自行回收；若返回 IGameEntry，所有权转移给会话，即使随后取消也由会话调用 StopAsync。

## 5. 资源请求与异步生命周期（ADR-0002，提案）

Framework 不感知主城/副本状态。业务拥有请求取消令牌与 generation（递增请求代号），资源层拥有底层加载操作和资源引用。对同一资源 key 合并底层加载，但每个调用者有独立等待状态和独立 lease（资源租约）。

```mermaid
sequenceDiagram
    participant D as DungeonFlow
    participant R as ResourceService
    participant U as Unity Loader
    D->>R: AcquireAsync(key, token)
    R->>U: Load or join
    D->>D: Cancel + generation++
    D->>R: Cancel caller wait
    U-->>R: Late completion
    R->>R: Complete valid waiters or reclaim
```

- 一个调用者取消不能直接取消其他调用者共享的加载。
- 无有效等待者且无持有者时，若底层不能取消，完成后按缓存策略释放或短时保留。
- 将等待者计数、有效租约数、Bundle 依赖数分别记录，不混为一个引用计数。
- 业务在 await 后同时检查取消状态和 generation。即使取消与完成竞争导致已取得 lease，也要释放 lease；成功转移所有权后由场景作用域持有并统一释放。
- 缓存零引用不是立即卸载的充分条件；还要考虑依赖、实例所有权、预算与回收策略。
- 加载失败清除 in-flight 状态，通知全部有效等待者，并允许后续重新请求。

## 6. Codex 实现任务（阶段 1.1）

先读取 AGENTS.md 与本文件；若本地尚无 Unity 工程，使用用户指定的 Unity 2022.3.51f1c1 创建 URP 工程，不能擅自更换版本。若精确 Editor 不可用，报告阻塞，不伪造工程版本与测试结果。创建工程后提交实际生成的 ProjectVersion.txt、Packages/manifest.json、packages-lock.json 和 .meta 文件；忽略 Library、Temp、Logs、Obj、UserSettings 等本地产物。

| 路径（Assets/Game 下） | 交付项 |
|---|---|
| Contracts/ | Game.Contracts.asmdef、IGameEntry.cs、IGameEntryLoader.cs |
| Framework/ | Game.Framework.asmdef、最小日志/模拟服务 |
| Bootstrap/ | Game.Bootstrap.asmdef、StartupPipeline.cs、IStartupStep.cs、BootstrapSession.cs、GameBootstrap.cs、EditorEntryLoader.cs、模拟初始化步骤 |
| Hotfix/ | Game.Hotfix.asmdef、DemoGameEntry.cs |
| Presentation/ | Game.Presentation.asmdef（预留） |
| Tests/EditMode/ | 独立测试程序集，纯 C# 生命周期测试 |
| Tests/PlayMode/ | 独立测试程序集，Unity 启动适配与场景测试 |
| Assets/GameContent/Scenes/ | Bootstrap.unity（Build Settings 首个场景），可选空白 MainCity 测试场景 |

程序集引用使用第 2 节允许的边：Contracts 无业务引用（可启用 noEngineReferences）；Framework→Contracts；Bootstrap→Framework/Contracts；Hotfix→Contracts/Framework/Presentation（按需）；Presentation→Contracts。Bootstrap 绝不能静态引用 Hotfix。测试程序集可按测试需求引用目标程序集，禁止生产代码反向依赖测试。

实现顺序：建立工程与 asmdef → 实现契约与流水线 → 实现 Session → 挂载 Bootstrap 与 Editor loader → 添加测试与日志 → 更新实现状态。记录每步开始/结束、耗时、状态、异常与会话 ID；不要在高频帧循环中输出日志。首轮仅编辑器运行验证，不将 mock 当作正式热更新。不得增加无实际需求的服务定位器、全局事件总线或真实网络框架。

阶段出口：提交实际工程、测试代码、测试执行结果及设计差异（如有）；未运行的测试标记 Not Run。通过本节和第 7 节相关项目后才把阶段标为 Verified；再进入阶段 2 的资源系统设计。

## 7. 验收清单

| 场景 | 预期 |
|---|---|
| 正常启动 | 服务按序初始化，业务入口仅启动一次 |
| 第二步初始化失败（未调用 Stop） | 自动逆序清理第二步与第一步，业务不启动，Start faulted，State=Failed |
| 业务 Start 部分初始化失败 | 先 Entry.Stop，再逆序回收服务；保留原始启动异常 |
| 初始化尚未完成时 Stop | Stop 先取消、等待 Start 结束；不会并行释放正在初始化的服务 |
| Loader 同步返回 / 同步抛出 | Start Task 已发布，状态与清理正确 |
| Start 和清理均失败 | 保留启动异常与清理异常，其他清理继续执行 |
| Stop 在 Start 前调用 | 不启动服务，进入 Stopped；以后 Start 被拒绝 |
| 重复启动组件 / 连续进入 Play Mode | 不产生双会话，静态实例正确重置 |
| 退出期间收到迟到结果 | 不进入 Running；已取得入口仍清理 |
| 切换主城测试场景 | Bootstrap 跨场景存活，业务启动不重复 |
| 入口加载中取消 | 不启动过期业务，取得的入口可清理 |
| 多次停止 | 复用停止任务，资源不重复释放 |
| 步骤清理异常 | 尽可能清理后续步骤，错误可观测 |
| AOT 依赖检查 | Bootstrap 与 Framework 均不编译引用 Hotfix |
| 两个调用者共享资源，一个取消（后续资源阶段） | 另一调用者正常取得租约，底层不误取消 |

性能要求：启动阶段记录每个步骤耗时、失败原因与总耗时，先建立设备基线，不虚构具体性能指标。后续增加超时、重试、进度、版本更新与内存峰值监控。

## 8. 当前限制与后续演进

### v0.2 引擎基线调整

按项目要求由 Unity 6 调整为 `2022.3.51f1c1`。程序集划分、Task 启动流水线、IGameEntry 与生命周期管理原则保持不变，仍须实际编译验证。渲染阶段改用 URP 14.x 对应的 ScriptableRendererFeature、ScriptableRenderPass、RTHandle 与 Blitter 等接口；Unity 6 URP 17 的 RecordRenderGraph 等接口不作为本工程实现依赖。Render Graph 生命周期和资源复用原理仍作为分析参考。创建工程时由实际 Editor 生成 ProjectVersion.txt 并提交 Packages 版本锁文件，不臆造编辑器 revision。参考：[Unity 2022.3 手册](https://docs.unity3d.com/2022.3/Documentation/Manual/index.html)、[URP 17 升级说明](https://docs.unity3d.com/6000.0/Documentation/Manual/urp/upgrade-guide-unity-6.html)。



### v0.3 生命周期与实现规格调整

补齐启动失败主动回滚、Stop 任务先发布、入口所有权、重复实例防护和具体工程验收；保持 B 的单向依赖，在跨域入口采用接口隔离。第一阶段仍为设计草案，未执行 Unity 编译与测试；不保证进程退出时完成异步清理，不支持内部重入等待、自动重启或强制中止不响应取消的底层任务。实际 MonoBehaviour、程序集配置、模拟 loader 和测试代码由 Codex 实现。下一阶段优先完善资源租约、共享加载、取消竞争与资源所有权，再接入真实热更新加载器。
