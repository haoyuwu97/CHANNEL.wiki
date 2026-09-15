---
type: decision
up: "[[index_CHANNEL]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pyproject.toml"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/channelio/api.py"
decided_at: 2026-09-15
---

# PILOTS／CHANNEL 独立运行与可选 AI 的归属

用户在 2026-09-15 明确：所有 AI 相关组件归 CHANNEL；PILOTS 与 CHANNEL 无缝衔接，同时两个 package 在不使用 AI 时都必须能够独立工作。

## Question

如何组织两个 package，使联合研究流程和独立物理计算同时成立？

## Options considered

- 两个独立 package，通过显式数据协议衔接，AI 作为 CHANNEL 内的可选能力：符合用户目标，也能单独验证各包。
- 把 AI 作为第三个必需 package，或要求使用 PILOTS 时同时安装 CHANNEL：增加强制依赖，与用户要求不符。这里是用于澄清边界的对照，未声称用户曾选择过它。

## Decision

**本页是用户明确的架构决定，不是声称全部功能已实现。**

| 组件 | 职责与依赖约束 |
|---|---|
| PILOTS | 独立进行轨迹、物理观测量、统计与来源记录；核心不依赖 CHANNEL 或 AI |
| CHANNEL 物理核心 | 可使用解析关系、用户提供的数据或传统闭合独立求解，不强制运行 PILOTS 或 AI |
| CHANNEL 的 AI 能力 | 学习、预测不确定性和选样等相关组件全部归 CHANNEL；启用后参与材料关系与反馈，关闭时不阻止物理核心工作 |
| 两包接口 | PILOTS 输出可审计观测量，由明确的转换与校验接入 CHANNEL；非 AI 串联必须成立 |

产品内 AI/ML 的可选性与“是否用 Codex 维护 Wiki”是两回事；Wiki 工具不能成为两包科学计算的必需依赖。

## Rejected alternatives

- 不把 PILOTS 退化成只能给 AI 喂数据的前处理器。
- 不把 CHANNEL 物理求解强制绑定训练模型、外部 API key 或在线服务。
- 不把 AI 组件画成必须另建仓库的第三个 package。

## Revisit triggers

仅在用户改变职责或依赖边界时修改这个决定。某个接口尚未跑通、某个 AI 功能尚未验证，是实现待办，不自动推翻架构。

## 验收组合

依次保留 PILOTS 单独非 AI、CHANNEL 单独非 AI、PILOTS→CHANNEL 非 AI、PILOTS→CHANNEL 可选 AI 的可复现实例。AI 关闭时不能隐式加载训练依赖；AI 开启时要记录模型、数据划分与证据范围。它们是未来验收条件，并非本次通过记录。

具体输入协议见[接口契约](PILOTS-CHANNEL-Interface)，当前实现与验证状态见[证据状态](Evidence-Status)。

## 关联项目

另一侧维护同一决定：[ PILOTS 架构页](https://github.com/haoyuwu97/PILOTS/wiki/Standalone-And-AI-Architecture)。更改职责约束时同步两边，具体源码证据仍由各包 Wiki 分别维护。

## 来源

- [PILOTS/CMakeLists.txt](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/CMakeLists.txt)
- [PILOTS/python/pyproject.toml](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/python/pyproject.toml)
- [CHANNEL/python/channelio/api.py](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/channelio/api.py)

See also: [主页](Home_CHANNEL), [索引](index_CHANNEL).

关联阅读：[CHANNEL-Code](CHANNEL-Code)。
