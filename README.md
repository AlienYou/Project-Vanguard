# Project Vanguard

面向移动端第三人称联机 ARPG 的 Unity 客户端技术验证工程。重点为资源管理、热更新、复杂战斗系统、渲染性能与工程化。

## Design documents

- [第一阶段：客户端基础架构与启动系统](Docs/01-Architecture-and-Bootstrap.md) — v0.1 / Draft
- [研发协作与同步规范](AGENTS.md)

## Roadmap

1. 基础架构与启动系统
2. 资源生命周期、共享加载与内存预算
3. 热更新、版本发布与异常恢复
4. 3C 与复杂战斗系统
5. URP 渲染与性能预算
6. 网络同步与预测
7. 工程化、测试与验收

当前仅有设计草案，尚未完成 Unity 工程实现和运行验证。技术基线暂定 Unity 6、URP、HybridCLR 与 AssetBundle，接入时确认具体版本。
