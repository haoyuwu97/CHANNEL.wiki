---
type: synthesis
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/README.md"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/CMakeLists.txt"
---

# CHANNEL 证据状态：理论、实现与验证

本页是 2026-09-14 的源码与文档入库基线，明确区分来源声明、静态实现事实、静态推导和实际验证结果。

## 审查范围与来源版本

- 主仓库：haoyuwu97/CHANNEL，提交 `5ebf04826429dcb0b543dde7c210afc4b69555f1`；本次开始时主仓库工作区干净。
- 来源：[README](CHANNEL-README)、[Theory vNext](CHANNEL-Theory-vNext)、[关键代码](CHANNEL-Code)；各页 source URL 固定到此提交，可追溯原文。
- 阅读理论 TeX，不把相邻 PDF 视为独立核验的证据。
- `git ls-files '*test*' '*results*' '*.dat' '.github/*'` 未列出匹配文件；完整 tracked 文件清单中存在 build 产物、一个示例 INI，但未识别到科学 benchmark/运行结果。CMakeLists.txt 未注册测试。这仅描述此仓库快照，不断言作者从未在其他地方验证。
- 本次没有重新构建或执行模拟，没有产生新的科学实验结果；不将静态审查改写成运行通过。

## 三类证据对照

| 项目 | 理论声明 | 已有实现（静态） | 已验证结果 |
|---|---|---|---|
| Kernel → 连续介质 | reservoir 锚定、明确单位与 q0 | 文件/常量 kernels、Born、插值、q0 B 强制 h=1 | 未见外部分子数据校准或端到端结果 |
| Closure A/B/C | 两类 Ω closure 与 μ closure | 分支存在；A/B 未严格隔离 extra，C 有配置冲突 | 未见模式对照和 C 可积性结果 |
| Poisson/稳态 | Dirichlet、局部平衡、自洽 | Thomas + Picard；有 converged 字段 | 未见解析解/网格收敛结果 |
| 动态 PNP | SG、守恒、正性 | 隐式三对角、反应分裂、裁零 | 未见时间步、守恒、稳态一致性数据 |
| Redox | 详细平衡、反馈、counterion 耦合 | logistic/Newton、指数反应更新 | 未见反应 benchmark |
| Audits | Gauss、Maxwell、收敛、C 可积性 | 稳态 Gauss/Maxwell；C energy N/A | 未见可追溯的通过记录 |
| OECT | 可插拔电流代理 | map_to_ID，动态输出可选 ID | 未见实验标定/预测误差 |
| 多维/微结构 | Level-0/1/2 路线图 | 仅看到 1D | 未实现的路线图不能列为成果 |

## 差距索引

1. **文档/代码口径不同：** 理论比较 Q_gate 与 Q_vol，代码包括 Q_left；C* 面积/体积单位也需区分。见[验证与输出](Verification-And-Outputs)。
2. **确定的配置路径冲突：** Python run_from_pilots 的 C 模式写入被 C++ 拒绝的 explicit_counterion_coupling=true。见[关键代码](CHANNEL-Code)。
3. **静态事实与待测后果：** cell-centered 网格与 Poisson/charge 边界距离不一致；SG 组装的零通量比值按源码代数与理论指数符号相反。见[求解器](Continuum-Solvers)，本次未测误差。
4. **反应源项：** reaction-last 路径没有对应 counterion 扣减；feedback Newton 的 J 量纲残差容差需审视。见[Redox 模型](Redox-Model)。
5. **模型输入边界：** 未自动校验 reservoir 锚点/h≤1，extra 可在 A 生效，constant kernels 可忽略 C 输入文件。见[Kernel 协议](Kernel-Protocol)和[闭合模式](Closure-Modes)。
6. **“通过”语义：** CLI exit 0 不保证收敛或 verify 通过，C 的 energy_ok=true 表示 N/A，动态终态的稳态壳元数据不能充当验证。见[验证与输出](Verification-And-Outputs)。

## 2026-09-15 架构澄清

用户明确所有 AI 相关组件归 CHANNEL，PILOTS 与 CHANNEL 要无缝衔接，同时两个 package 均能不使用 AI 独立运行。见[架构决定](Standalone-And-AI-Architecture)与[接口契约](PILOTS-CHANNEL-Interface)。这更新职责边界，不把计划或未纳入当前源码的 AI 组件标记为验证完成；上方 2026-09-14 的代码审查结论仍保留其版本范围。

PILOTS 侧已建立独立的[证据状态页](https://github.com/haoyuwu97/PILOTS/wiki/Evidence-Status)。SAI 中的 AI 工作是 CHANNEL 的可选内部能力，不再描述成必须另建的第三个 package。

## 对 SAI fellowship 的使用边界

用户已说明 CHANNEL 对应 SAI fellowship 项目；当前材料未提供 proposal、fellowship 正式名称/要求、里程碑或实验数据。可据此描述“已建立的研究代码和待验证模型”，不可推断项目验收完成、创新性已证实或器件预测已验证。

后续若接入 proposal，应建立目标→实现→实验→交付物的对应关系；这是建议，尚未执行。先核验上述数值/接口差距，再积累带配置和原始输出的验证记录，有助于使研究汇报中的每项结论有依据。

## 原始来源链接

- [README.md](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/README.md)
- [docs/CHANNEL_theory_vNext.tex](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex)
- [CMakeLists.txt](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/CMakeLists.txt)

See also: [索引](index_CHANNEL), [主页](Home_CHANNEL), [日志](log_CHANNEL), [README](CHANNEL-README), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [Kernel 协议](Kernel-Protocol), [闭合模式](Closure-Modes), [求解器](Continuum-Solvers), [Redox 模型](Redox-Model), [验证与输出](Verification-And-Outputs).
