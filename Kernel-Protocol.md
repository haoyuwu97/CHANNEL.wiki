---
type: concept
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/kernels.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/profile.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/io.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex"
---

# Kernel 输入、单位与双计数协议

Kernel 协议定义分子信息进入 CHANNEL 时必须保留的单位、参考态和分解约定。

## 理论声明：来源与单位

依据[理论来源](CHANNEL-Theory-vNext)的 Kernels / profiles、Reference anchoring、q0 protocol：

| kernel | 单位 | 参考态/语义 |
|---|---|---|
| εr(z;α) | 无量纲 | reservoir 为 εr_res，必须 >0 |
| ns(z) | m⁻³ | redox 位点密度 |
| ρ_base(z) | C m⁻³ | 固定背景自由电荷 |
| h_i(z;α) | 无量纲 | 可达体积分数，理论 0<h≤1，reservoir=1 |
| Δμ0_i(z;α) | J / 粒子 | 插入自由能偏移，reservoir=0 |
| ω_extra(z;α) | J m⁻³ | extra 能量密度 |
| φ_ex,i(z;α) | 无量纲 | μ-closure excess 势，reservoir=0 |

reservoir 的 ψ=0。c_res 是数密度 m⁻³，不是 mol/L；D 在当前 Species 中为每物种常数 m²/s。分子 kernels 的生成与参考态校准在 CHANNEL 外完成。

## q0_strategy 与 closure 是两组不同选项

`[kernel] parameterization=A`：显式 h_i，Δμ0_i 必须不重复包含可达体积效应。`parameterization=B`：Δμ0_i 已吸收该效应，代码强制 h_i=1、∂α ln h_i=0。

两种 q0 策略都计算 `Uex_i = q_i²/(8πε0 rBorn_i)(1/εr−1/εr_res)+Δμ0_i`，h 只进入理想熵与 drift 的 −ln h。不能把 q0 B 与[closure B](Closure-Modes)混淆。

## 已有实现

kernels.cpp 的 build_kernel_library/evaluate_kernels 读取常量或文件，计算上述 Uex 及 α 导数；rBorn≤0 或 q=0 时 Born 贡献取零。Profile1D 是 z 与 value 两列；FieldZAlpha 以 `# alpha: ...` 开头，各数据行为 z 和每个 α 的数值。

profile.cpp 实现区间内线性插值、区间外端点取值。KernelField 先在源 z 网格插值 α，再沿 α 插值 kernel/计算分段导数，最后插值回查询 z。当前 FieldZAlpha 构造器要求 z 和 α 严格递增且各至少两个点；虽然读取器/求值函数有单 α 分支，构造器会拒绝单 α，不能据此承诺单切片输入。

文件加载对 ns、ρ_base 使用 Profile1D；εr、h、Δμ0、ω_extra、φ_ex 可使用 α-field。代码检查 εr>0 和 q0 A 的 h>0，但未见 h≤1 或 reservoir 锚点自动校验。缺失 εr/ns/ρ_base 文件回退配置常量，h 默认 1，Δμ0/extra/φ_ex 默认 0；Mode C 另有配置要求。

## 已验证结果

本次没有外部 MD kernel 数据、参考态校准记录或端到端运行结果；上述结论属于静态实现审查。实际数据覆盖与校准需另行入库。

## 原始来源链接

- [src/channel/kernels.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/kernels.cpp)
- [src/channel/profile.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/profile.cpp)
- [src/channel/io.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/io.cpp)
- [docs/CHANNEL_theory_vNext.tex](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/docs/CHANNEL_theory_vNext.tex)

See also: [索引](index_CHANNEL), [README](CHANNEL-README), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [闭合模式](Closure-Modes), [Redox 模型](Redox-Model), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
