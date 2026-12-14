# Project Vanguard — 第一阶段：客户端基础架构与启动系统

- 版本：v0.2
- 状态：Draft（待评审、未运行验证）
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
    U->>B: OnDestroy
    B->>B: Cancel + 等待启动结束
    B->>E: StopAsync()
    B->>S: 逆序清理服务
```

状态：Created → Initializing → Running；异常进入 Failed，退出进入 Stopping → Stopped。每次启动拥有独立 CancellationTokenSource。启动失败须释放已进入初始化的服务（包括部分初始化失败的步骤），按逆序清理。停止必须幂等；不允许旧启动任务在新会话中提交结果。V0.1 不实现自动重试或并发重启。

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
        public StartupPipeline(IReadOnlyList<IStartupStep> steps) => _steps = steps;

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

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Game.Contracts;

namespace Game.Bootstrap
{
    public sealed class BootstrapSession
    {
        private readonly StartupPipeline _pipeline;
        private readonly IGameEntryLoader _loader;
        private readonly CancellationTokenSource _cts = new();
        private IGameEntry _entry;
        private Task _startup;
        private Task _shutdown;
        private bool _stopping;

        public BootstrapSession(StartupPipeline pipeline, IGameEntryLoader loader)
        { _pipeline = pipeline; _loader = loader; }

        // 仅允许主线程非重入调用；每个 Session 仅启动一次。
        public Task StartAsync()
        {
            if (_stopping) throw new InvalidOperationException("Session stopping");
            if (_startup != null) throw new InvalidOperationException("Already started");
            return _startup = StartCoreAsync();
        }

        private async Task StartCoreAsync()
        {
            var token = _cts.Token;
            await _pipeline.InitializeAsync(token);
            _entry = await _loader.LoadAsync(token);
            if (_entry == null) throw new InvalidOperationException("Missing game entry");
            token.ThrowIfCancellationRequested();
            await _entry.StartAsync(token);
            token.ThrowIfCancellationRequested();
        }

        public Task StopAsync()
        {
            if (_shutdown != null) return _shutdown;
            _stopping = true;
            return _shutdown = StopCoreAsync();
        }

        private async Task StopCoreAsync()
        {
            try
            {
                _cts.Cancel();
            }
            finally
            {
                try
                {
                    if (_startup != null)
                    {
                        try { await _startup; }
                        catch (OperationCanceledException) { }
                        catch (Exception) { /* 启动错误由调用者记录 */ }
                    }
                    if (_entry != null) await _entry.StopAsync();
                }
                finally
                {
                    try { await _pipeline.ShutdownAsync(); }
                    finally { _cts.Dispose(); }
                }
            }
        }
    }
}
```

### GameBootstrap：Unity 适配器（实现要求）

在 `Bootstrap.unity` 根对象上挂载 GameBootstrap MonoBehaviour；启动时由组合根构造 StartupPipeline 和 IGameEntryLoader（初期可用反射定位编辑器模拟入口），创建 BootstrapSession，await StartAsync 并记录异常。OnDestroy 发起 StopAsync、观察异常；不要假设 Unity 会等待 OnDestroy 的异步清理完成。场景切换或显式退出时优先由上层 await StopAsync 后再销毁对象。V0.1 由 Codex 补齐 MonoBehaviour 和本地入口加载器，并加入防重复启动、Play Mode 退出、异常日志测试。反射加载的类型在 IL2CPP 构建中须处理保留和裁剪；正式热更新阶段再替换 loader。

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

## 6. Codex 实现任务

1. 创建五个目录和 asmdef，按第 2 节定义引用关系；避免所有代码回落至 Assembly-CSharp。
2. 创建 Bootstrap 场景与启动适配器，提供编辑器模拟 IGameEntryLoader、DemoGameEntry 和两个可观测初始化步骤。
3. 实现上面的会话与流水线，并补齐状态日志、异常聚合、主线程与非重入约束；对停止与启动竞争进行测试。
4. 增加 EditMode / PlayMode 测试，检查启动顺序、失败逆序回收、取消后禁止业务启动及重复 Stop。
5. 将设计与实际差异记录到 ADR；禁止未经评审提前引入完整服务定位器、真实资源框架或热更新插件。

## 7. 验收清单

| 场景 | 预期 |
|---|---|
| 正常启动 | 服务按序初始化，业务入口仅启动一次 |
| 第二步初始化失败 | 第二步及第一步逆序清理，业务不启动 |
| 入口加载中取消 | 不启动过期业务，取得的入口可清理 |
| 多次停止 | 复用停止任务，资源不重复释放 |
| 步骤清理异常 | 尽可能清理后续步骤，错误可观测 |
| AOT 依赖检查 | Bootstrap 与 Framework 均不编译引用 Hotfix |
| 两个调用者共享资源，一个取消（后续资源阶段） | 另一调用者正常取得租约，底层不误取消 |

性能要求：启动阶段记录每个步骤耗时、失败原因与总耗时，先建立设备基线，不虚构具体性能指标。后续增加超时、重试、进度、版本更新与内存峰值监控。

## 8. 当前限制与后续演进

### v0.2 引擎基线调整

按项目要求由 Unity 6 调整为 `2022.3.51f1c1`。程序集划分、Task 启动流水线、IGameEntry 与生命周期管理原则保持不变，仍须实际编译验证。渲染阶段改用 URP 14.x 对应的 ScriptableRendererFeature、ScriptableRenderPass、RTHandle 与 Blitter 等接口；Unity 6 URP 17 的 RecordRenderGraph 等接口不作为本工程实现依赖。Render Graph 生命周期和资源复用原理仍作为分析参考。创建工程时由实际 Editor 生成 ProjectVersion.txt 并提交 Packages 版本锁文件，不臆造编辑器 revision。参考：[Unity 2022.3 手册](https://docs.unity3d.com/2022.3/Documentation/Manual/index.html)、[URP 17 升级说明](https://docs.unity3d.com/6000.0/Documentation/Manual/urp/upgrade-guide-unity-6.html)。



本文件是第一阶段设计草案，不是已验证的 Unity 工程。示例流水线使用 Task、串行初始化、显式顺序；不保证进程退出时完成异步清理，不支持重入或自动重启。实际 MonoBehaviour、程序集配置、模拟 loader 和测试代码待实现。下一阶段优先完善资源租约、共享加载、取消竞争与资源所有权，再接入热更新真实加载器。
