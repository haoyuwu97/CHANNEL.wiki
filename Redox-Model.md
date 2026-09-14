---
type: concept
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp"
---

# Redox：平衡、反馈与反应源项

Redox 模型连接位点占据 α、counterion 浓度和自由电荷；有对应代码，但守恒与动力学一致性尚缺运行证据。

## 理论声明

源自理论文档 Redox/doping site model，cX 单位 m⁻³，ns 单位 m⁻³，ΔG0 单位 J，KX 的单位使 KX cX 无量纲，σP 为每个位点的带符号基本电荷数。

`ω_redox = ns[kBT(α lnα+(1−α)ln(1−α))+αΔG0−kBT α ln(KX cX)]`。

平衡：`ln[α/(1−α)] = ln(KX cX) − β(ΔG0+σP eψ+F)`。

A/B 的每位点反馈 F [J] 为：

`F = Σ[c_i ∂αUex_i − kBT c_i ∂αln h_i]/ns − ε0(∂αεr)(∂zψ)²/(2ns) + (∂αω_extra)/ns`。

动力学：`∂tα=kon cX(1−α)−koff α`，且 `kon/koff=KX exp[−β(ΔG0+σP eψ+F)]`。

## 已有实现

stationary.cpp 无反馈用 logistic，有反馈计算 F 后有界 Newton 更新并在外层 mixing。显式 counterion coupling 解 `ln[cX/(hX c_res,X)]+β(Uex_X+qXψ)−nsα/cX=0`，来自能量对 cX 的导数。该选项与 feedback 不同。

dynamic.cpp 对固定步内 cX/ψ/F 使用指数松弛；koff≤0 时直接设为局部平衡。α 裁到 [1e-15,1−1e-15]。reaction_first=true 时给 counterion 输运 RHS 加 `S_X=−ns(α_new−α_old)/dt`；reaction_first=false 时反应后未看到对应浓度扣减。非 mobile 或 D≤0 的物种跳过 transport，也不会在该路径应用源项。

## 差距与验证状态

上述 reaction-last 源项缺失是静态代码事实；对总量守恒的具体误差未测量。稳态 counterion 的能量导数耦合与瞬态扣减源项是否在选定模型中一致，也需独立平衡/守恒测试。

有反馈 Newton 用 `abs(f)<1e-10`，f 是 J，而不是无量纲残差；这是源码阈值，不是验证结果。需评估该容差与 kBT 尺度的关系并检验求解残差，不能用已存在 Newton 分支推断收敛正确。

本次未找到 redox benchmark、反应总量守恒记录或详细平衡数值测试。Mode C 在配置层禁止此 Ω-based feedback 和显式 counterion coupling。

## 原始来源链接

- [docs/CHANNEL_theory_vNext.tex](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex)
- [src/channel/stationary.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp)
- [src/channel/dynamic.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp)
- [src/channel/config.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp)

See also: [索引](index_CHANNEL), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [Kernel 协议](Kernel-Protocol), [闭合模式](Closure-Modes), [求解器](Continuum-Solvers), [验证与输出](Verification-And-Outputs), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
