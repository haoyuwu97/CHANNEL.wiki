---
type: concept
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/include/channel/config.hpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/kernels.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/functional.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp"
---

# Closure A/B/C：定义与实现边界

Closure 决定化学势与能量模型；它独立于 kernel parameterization 的 q0 A/B。

## 理论声明

以下 β=1/(kBT)，q_i=κ_i e，能量 Uex 单位 J：

| 模式 | 化学势/能量 | 稳态浓度与 drift |
|---|---|---|
| A | μ_i=kBT ln[c_i/(h_i c_res,i)]+Uex_i+q_iψ；定义 Ω | c_i=h_i c_res,i exp[−β(Uex_i+q_iψ)]；Φ_i=β(Uex_i+q_iψ)−ln h_i |
| B | A 加 ∫ω_extra(z;α)dz；α 反馈多 ∂αω_extra/ns | 固定 α 时离子公式同 A；extra 通过 redox/α 间接作用 |
| C | μ_i/kBT=ln(c_i/c_res,i)+φ_ex,i+βq_iψ；默认无 Ω | c_i=c_res,i exp[−φ_ex,i−βq_iψ]；Φ_i=φ_ex,i+βq_iψ |

这些浓度公式不包括 A/B 显式 counterion coupling 的额外项，后者见[Redox 模型](Redox-Model)。

## 已有实现与配置限制

config.cpp 将 mode 转小写并检查 a/b/c；stationary.cpp 与 dynamic.cpp 区分 C 与非 C 分支；functional.cpp 对 C 的 Ω 各分量返回 NaN。

Mode C 必须设置 `enable_feedback=false`、`explicit_counterion_coupling=false`；后者默认是 true，必须显式覆盖。每个 mobile species 要有 phi_ex_file。应使用 `kernel.source=files`：静态源码显示 `source=constant` 分支会把 φ_ex 设为零，即使配置给了文件名。Python 包装器冲突见[关键代码](CHANNEL-Code)。

A/B 的实现分支未严格隔离 ω_extra：build_kernel_library 在 files 模式读取 extra，compute_Omega 及 feedback 对非空 extra 加和，不以 closure==b 限定。因此 **在 A 中提供 extra 文件也会参与 Ω/反馈**；“只在 B 生效”是命名意图，不是当前强制边界。

## 已验证结果与待补证据

本次只确认实现路径。未发现 A/B/C 同一条件下的对照结果、Mode C 可积性/路径无关性测试或 Ω 重建实现。C 的能量 audit 不适用，不能解读成通过。

## 原始来源链接

- [src/channel/config.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp)
- [include/channel/config.hpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/include/channel/config.hpp)
- [src/channel/kernels.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/kernels.cpp)
- [src/channel/functional.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/functional.cpp)
- [src/channel/stationary.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp)
- [src/channel/dynamic.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp)

See also: [索引](index_CHANNEL), [README](CHANNEL-README), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [Kernel 协议](Kernel-Protocol), [求解器](Continuum-Solvers), [Redox 模型](Redox-Model), [验证与输出](Verification-And-Outputs), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
