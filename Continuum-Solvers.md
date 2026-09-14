---
type: concept
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/grid.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/poisson.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/observables.cpp"
---

# 连续介质求解器：稳态、输运与边界

CHANNEL 以一维网格上的 Poisson、稳态 Picard 和瞬态 SG 路径实现连续介质求解；数值正确性需独立证据。

## 理论声明

方程与默认边界见[理论来源](CHANNEL-Theory-vNext)：ψ 左端 0、右端 VG；离子左端 reservoir、右端 no-flux；稳态局部平衡，瞬态使用反应/输运分裂。

## 已有实现

- Grid1D：N≥2，dz=d/N，cell center=(j+0.5)dz。
- Poisson：三对角 Thomas，内部面 εr 算术平均。两端把给定 ψ 值加入 RHS；没有多维网格或通用边界插件。
- 稳态：按 α 算 kernels → 更新局部平衡 c → Poisson → ψ damping → α 更新及 damping。以 max|Δψ|<tol 且 max|Δα|<tol 判断收敛，不是 Poisson residual 或浓度残差判据；末尾重算 K、c、charge、Ω，没有再做最后一次 Poisson。浓度指数被限制在 [−700,700]。
- 瞬态：先以 VG0 解稳态作初值；步内新电压/旧电荷 Poisson → 反应或输运 → 最终新电荷 Poisson。初始稳态 `converged` 未用于阻断动态执行。
- 波形：step、sine、triangle、file。步数 ceil(t_end/dt)，最后记录时间可能超过请求的 t_end。
- SG：B(x)=x/(exp(x)−1)，含小 x 展开与大 x 渐近分支；每物种常数 D，mobile=false 或 D≤0 时跳过输运。解后将负浓度裁为零。

## 静态发现的差距：不是已测量误差

**边界距离不一致：** 网格首末中心离物理边界 dz/2；poisson.cpp 的端点系数与 observables.cpp 的边界导数使用 dz，而 dynamic.cpp 的 reservoir 输运使用 dz/2。需解析解/网格收敛测试量化；即使 Poisson 和 charge 共用离散使电荷闭合通过，也不能据此证明边界几何正确。

**SG equilibrium 符号需核验：** 令 ΔΦ=Φ[j+1]−Φ[j]，代码 A=D/dz B(ΔΦ)、B=D/dz B(−ΔΦ)，组装对应内部面通量 `B*c_j−A*c_(j+1)`。按此源码代数推导，零通量给 c_(j+1)/c_j=exp(+ΔΦ)，而理论 J=−D(∂c+c∂Φ) 要求 exp(−ΔΦ)。这是静态推导的疑似符号问题，本次没有运行对照，不能记录为已测得的动态错误幅度。

浓度裁零只能保证输出非负，不能证明离散本身保持正性或守恒；反应源项限制见[Redox 模型](Redox-Model)。

## 已验证结果

未在本次来源中发现解析解对照、网格/时间步序列或动态→稳态一致性数据。本次未运行模拟。验证门槛见[验证与输出](Verification-And-Outputs)。

## 原始来源链接

- [src/channel/grid.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/grid.cpp)
- [src/channel/poisson.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/poisson.cpp)
- [src/channel/stationary.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp)
- [src/channel/dynamic.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp)
- [src/channel/observables.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/observables.cpp)

See also: [索引](index_CHANNEL), [README](CHANNEL-README), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [闭合模式](Closure-Modes), [Redox 模型](Redox-Model), [验证与输出](Verification-And-Outputs), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
