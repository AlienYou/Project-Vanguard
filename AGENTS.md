# Project Vanguard — 研发协作规范

## 文档与代码同步

- GitHub 为项目设计与代码的统一版本来源。每次设计或修改任务先读取相关现有文档和实现，保留已有有效变更；确认方案后更新对应 Markdown、必要的 ADR 和 README 索引。
- 当前默认分支为 master。仅提交当前任务授权范围内的变更；不覆盖无关内容、不强制推送。冲突时重新读取并合并，重大或不确定变更使用独立分支及 PR。
- 每次提交使用清晰的 commit message，并在回复中提供变更文件、提交链接、测试状态与未完成事项。仅在实际提交成功后报告同步成功。
- 文档使用 UTF-8 Markdown；架构和时序图优先 Mermaid。系统设计应覆盖目标、非目标、模块职责、依赖、生命周期、接口、异常、预算、权衡、测试及验收。
- 状态区分 Draft、Reviewed、Approved、Implemented、Verified；未经编译或测试不得声称验证完成。设计发生变化时记录原因和影响。
- 仓库当前公开：禁止提交凭据、个人资料、商业项目内部代码和未经授权的素材。

## 工程约束

- 引擎版本固定为 `2022.3.51f1c1`（中国版），不得自行升级或改用 Unity 6 / 国际版。创建工程时提交编辑器生成的 `ProjectSettings/ProjectVersion.txt` 与 Packages 版本锁文件，不手工伪造 revision。
- URP 以 14.x 为规划基线，具体版本以实际工程锁文件为准。自定义渲染优先采用 ScriptableRendererFeature、ScriptableRenderPass、RTHandle 与对应版本的 Blitter API；不得直接使用 Unity 6 / URP 17 的 RecordRenderGraph、TextureHandle 等新接口作为 URP 扩展实现。Render Graph 原理仍可用于分析和未来演进。
- HybridCLR 必须针对该精确中国版 Editor、IL2CPP 工具链及目标平台完成兼容验证后锁定版本；不默认国际版同号构建产物可混用。

- Framework 不反向依赖具体游戏业务；AOT 不编译引用 Hotfix；跨域使用稳定契约。
- 资源所有权明确，取消等待与取消共享底层加载分离；异步完成后检查业务生命周期。
- 先满足当前阶段需求，不提前引入未经讨论的大型框架。所有第三方版本在接入时检查兼容性。
- 实现后同步设计差异及测试结果；不能实际运行 Unity 时明确标注未验证。

## 当前阶段

阅读 [第一阶段设计](Docs/01-Architecture-and-Bootstrap.md)。先实现最小启动闭环、程序集边界及生命周期测试，再推进资源系统。
