---
type: index
up: "[[index_CHANNEL]]"
---

# CHANNEL

CHANNEL 接收分子 profiles/kernels，求解一维静电、离子输运和可选 redox，并可映射到器件电流代理。用户于 2026-09-15 明确所有 AI 相关组件归 CHANNEL，且 CHANNEL 与 PILOTS 均须支持无 AI 独立运行；见[架构决定](Standalone-And-AI-Architecture)。

本 wiki 是研究记忆；阅读能力声明时，请同时查看[证据状态](Evidence-Status)，区分理论、已有代码与已验证结果。当前未入库可追溯的科学验证运行。

## Categories

### Source summaries

- [README](CHANNEL-README) — 范围和运行入口。
- [Theory vNext](CHANNEL-Theory-vNext) — 理论与设计目标。
- [关键代码](CHANNEL-Code) — 实现地图。

### Models and implementation

- [Kernel 协议](Kernel-Protocol) — 单位与参考态。
- [Closure A/B/C](Closure-Modes) — 模型选项。
- [连续介质求解器](Continuum-Solvers) — 数值方法与待核验差距。

### Evidence and verification

- [证据状态](Evidence-Status) — 优先阅读的研究基线。
- [验证与输出](Verification-And-Outputs) — 如何解读检查结果。

### Wiki conventions

- [Schema](SCHEMA_CHANNEL) — 维护规则。
- [日志](log_CHANNEL) — 更新历史。


### Architecture and integration

- [两包独立与 AI 归属](Standalone-And-AI-Architecture) — 用户明确：AI 全部归 CHANNEL，两包均须支持无 AI 独立运行。
- [PILOTS 接口契约](PILOTS-CHANNEL-Interface) — 具名数据列、单位、参考态和非 AI 串联的验收边界。

## Navigation

[索引](index_CHANNEL)包含全部页面，包括[Redox 模型](Redox-Model)。SAI fellowship 的具体 proposal 和验收标准尚未入库。

See also: [索引](index_CHANNEL), [证据状态](Evidence-Status).
