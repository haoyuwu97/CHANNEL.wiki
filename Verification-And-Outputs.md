---
type: concept
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/verify.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/observables.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/functional.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/device.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/main.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/io.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/include/channel/config.hpp"
---

# 验证逻辑、输出语义与证据门槛

验证函数定义程序计算哪些检查；只有附带配置、运行输出和判据的结果才能升级为已验证结论。

## 已有检查：阈值均为代码设置，不是实测指标

来源为 observables.cpp 的 compute_charge 与 verify.cpp 的 verify_stationary：

| 检查 | 当前实现 | 限制 |
|---|---|---|
| Gauss charge closure | abs(Q_vol−Q_left−Q_gate) ≤ 1e-6 max(1,abs(Q_gate)) | 电荷单位 C m⁻²；包含左右两端，不只是 Q_gate vs Q_vol |
| Dirichlet Maxwell，A/B | dΩ/dVG 对称差分，与 Q_gate 比较；abs(差)/max(1,abs(Q_gate)) < 1e-2 | 名称 energy_rel_error 不代表始终按实际 Q_gate 相对归一；小电荷时分母固定为 1 |
| C 的 energy audit | Ω、dΩ/dVG、误差为 NaN，energy_ok=true | N/A，不能说通过；未实现可积性替代检查 |
| 电容 | C_eq=[Q(VG+δV)−Q(VG−δV)]/(2δV) | F m⁻²；C_star_eq=C_eq/d，F m⁻³ |

δV 默认 1e-3 V；verify 在非正 cap_deltaV 时也回退此值。差分所用 plus/minus 稳态解的 converged 未在 verify 或电容路径中作为必需条件检查。compute_Omega 用中心点梯度积分，边界/离散一致性须另查[求解器](Continuum-Solvers)。

## CLI 与持久化输出

main.cpp 在 `<output_dir>/config_used.ini` 保存输入副本；稳态写 `stationary/results.json`、psi.dat、各 c_species.dat、可选 alpha.dat、kernels_core.dat。动态写 `dynamic/timeseries.dat`，列为 t [s]、VG [V]、Q_gate/Q_vol [C m⁻²]、αbar、Ω [J m⁻²]，可选 ID [A]，以及 dynamic/final 下的终态文件。

- CLI 将验证结果打印到 stdout；未把完整 VerificationReport 写入 JSON，也不因 verify 失败或稳态不收敛而自动返回非零退出码。因此 exit 0 / Done 不能作为科学验证通过。
- summary 值是字符串，由 `std::to_string` 等生成；小数精度可能丢失。dat 使用流默认精度。严格误差分析应保存足够精度，不能把序列化后零值当作原始精确零。
- 子目录 results.json 的 `config_used` 写作 `config_used.ini`，但 main 只在 output root 复制该文件，不能盲目按 JSON 所在目录寻找它。
- dynamic/final 借用 StationarySolution 壳写输出，没有填充最终 Ω、迭代数/收敛状态；这些字段不能作为终态稳态验证结果。
- αbar 是 ns 加权平均，无位点时回退简单平均。device 的 μ=μ0 exp(μ_alpha αbar)，普通映射 Qeff=abs(Q_gate)，map A 用 abs(Cdyn VG)，I=μQeff(Wch/L)VD；这仍是理论称作 placeholder 的器件代理，没有实验标定证据。

## 已验证结果登记

截至本次入库，**没有从所审查仓库材料中识别出可登记的科学验证运行**。构建产物存在、函数存在、输入示例存在都不足以填充结果表。本次没有重新编译或运行模拟。

以后登记至少需要：源码提交、配置与 kernel 来源/单位、运行命令和环境、原始结果及 stdout/stderr、收敛状态、判据和误差、适用条件。验证某个常量 kernel 算例不能推广成全材料或全部 closure 验证。

建议补证据但尚未执行：解析 Poisson 与边界距离检查；固定场 SG 平衡符号检查；动态到稳态一致性；reaction-first/last 总量平衡；A/B 的 Maxwell 与网格/δV 收敛；Mode C 可积性；器件实验标定。

## 原始来源链接

- [src/channel/verify.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/verify.cpp)
- [src/channel/observables.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/observables.cpp)
- [src/channel/functional.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/functional.cpp)
- [src/channel/stationary.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/stationary.cpp)
- [src/channel/dynamic.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/dynamic.cpp)
- [src/channel/device.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/device.cpp)
- [src/main.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/main.cpp)
- [src/channel/io.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/io.cpp)
- [include/channel/config.hpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/include/channel/config.hpp)

See also: [索引](index_CHANNEL), [README](CHANNEL-README), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [闭合模式](Closure-Modes), [求解器](Continuum-Solvers), [Redox 模型](Redox-Model), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
