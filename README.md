# Project Vanguard

面向移动端第三人称联机 ARPG 的 Unity 客户端技术验证工程。重点为资源管理、热更新、复杂战斗系统、渲染性能与工程化。

## Design documents

- [第一阶段：客户端基础架构与启动系统](Docs/01-Architecture-and-Bootstrap.md) — v0.3 / Draft（阶段 1.1 实现规格已补齐）
- [第二阶段：资源管理系统](Docs/03-ResourceSystem.md) — v0.4 / Draft（阶段 2.1–2.4 资源所有权、Bundle/实例生命周期、调度、缓存与内存预算、场景事务；设计覆盖全部子阶段，工程验收待完成）
- [研发协作与同步规范](AGENTS.md)

## Roadmap

1. 基础架构与启动系统
2. 资源生命周期、共享加载与内存预算
3. 热更新、版本发布与异常恢复
4. 3C 与复杂战斗系统
5. URP 渲染与性能预算
6. 网络同步与预测
7. 工程化、测试与验收

当前仅有设计草案，尚未完成 Unity 工程实现和运行验证。引擎版本锁定为 Unity 2022.3.51f1c1（中国版）。URP 以 14.x 为规划基线，具体补丁版本以工程实际安装及 Packages/packages-lock.json 为准；HybridCLR、AssetBundle 接入时验证兼容性。
