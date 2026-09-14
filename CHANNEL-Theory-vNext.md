---
type: source-summary
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex"
---

# CHANNEL Theory vNext：理论声明

理论文档规定从 MD kernels 到连续介质与器件响应的可审计模型；本页将方程、设计意图与已验证结论分开。

## 来源与贡献

标题：CHANNEL Theory vNext: MD → Kernels → Continuum → Device。文档日期 January 28, 2026；作者栏为 CHANNEL，源文件注释说明由 ChatGPT-5.2 Pro 生成。本次完整阅读 `.tex`；没有单独核验 PDF 与 TeX 是否一致。它是项目理论说明，不能据此宣称经过同行评审或实验验证。

贡献是分离不变的守恒/电静力学/通量结构与材料相关 closure，并设计可追溯的热力学审计。Provenance 段声称与当前实现对齐；该声明需结合[证据状态](Evidence-Status)中的差异阅读。

## 核心理论与条件

对 z∈[0,d] 的 1D slab，状态为 c_i(z,t) [m⁻³]、ψ [V]、α [无量纲]：

- `∂t c_i + ∂z J_i = R_i`，`J_i = −D_i c_i/(kBT) ∂z μ_i`。
- `ρ_free = ρ_base + Σ q_i c_i + σP e ns α`；`−∂z(ε0 εr ∂zψ)=ρ_free`。
- 电压控制：ψ(0)=0、ψ(d)=VG。默认输运左端为 reservoir，右端离子无通量。
- Dirichlet 电焓密度 `ω_field = −ε0 εr (∂zψ)²/2 + ψρ_free`。
- Ω-based 模式的离子能量密度为 `Σ[kBT c_i(ln(c_i/(h_i c_res,i))−1)+c_i Uex_i]`。
- `Ω=∫ω dz`，此一维按单位面积归一，单位 J m⁻²；不是整个器件总能量。

[Kernel 协议](Kernel-Protocol)保留单位、reservoir 锚点和 q0 双计数约束；[闭合模式](Closure-Modes)保留 A/B/C；[Redox 模型](Redox-Model)保留平衡与动力学方程。

## 观测量与验证意图

理论定义 Q_gate=−ε0 εr(d)∂zψ(d)，Q_vol=∫ρ_free dz，均 C m⁻²。文档称两者的差可用于 Poisson audit，但代码实际比较 Q_vol 与 Q_left+Q_gate；不能忽略左边界贡献。详见[验证与输出](Verification-And-Outputs)。

理论用对称电压差分估计电容，并写 `dΩ_eq/dVG=Q_gate`（其符号约定）。文档的 C* 差分公式量纲为 F m⁻²；代码另提供除以厚度的体积电容 F m⁻³。正性、网格/时间步收敛和 Mode C 可积性检查是要求/建议，不是本次发现的已完成验证。

## 路线图，尚非现有实现

Level-0：2D/3D geometry + 厚度方向 1D kernels；Level-1：多局部状态函数库；Level-2：显式空间微结构和各向异性输运。理论称多维扩展可替换梯度及离散，但本次只看到 Grid1D 和一维求解器，不能记为已实现的多维能力。

## 值得保留的原文

“Invariant skeleton (must stay explicit, not black-boxed).” — Goals and scope。

## 原始来源链接

- [docs/CHANNEL_theory_vNext.tex](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex)

See also: [索引](index_CHANNEL), [README](CHANNEL-README), [关键代码](CHANNEL-Code), [Kernel 协议](Kernel-Protocol), [闭合模式](Closure-Modes), [求解器](Continuum-Solvers), [Redox 模型](Redox-Model), [验证与输出](Verification-And-Outputs), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
