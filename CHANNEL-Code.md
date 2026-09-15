---
type: source-summary
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/main.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/channelio/api.py"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/CMakeLists.txt"
---

# CHANNEL 关键代码：实现地图

这份静态源码审查把理论概念对应到实际函数；“已实现”仅表示存在代码路径，不表示运行通过或物理准确。

## 来源与贡献

来源为 CHANNEL 仓库的 C++ 核心、CLI、Python 包装器及构建配置，归属仓库作者；固定提交见[证据状态](Evidence-Status)。本次阅读 main、config、grid、profile、io、kernels、functional、poisson、stationary、dynamic、observables、device、verify 的 `.cpp`，以及 config.hpp 和 Python api.py。

## 实现地图

| 文件 / 函数 | 代码行为 | 主题 |
|---|---|---|
| src/main.cpp / main | 配置→目录与配置副本→网格/kernels→稳态/动态→输出；verify 仅用于稳态 | [验证](Verification-And-Outputs) |
| config.cpp / load_config | 解析 INI、默认参数、模式兼容性检查 | [闭合](Closure-Modes) |
| grid.cpp / Grid1D | dz=d/N，zc=(j+0.5)dz，zf=j dz | [求解器](Continuum-Solvers) |
| profile.cpp、io.cpp、kernels.cpp | profiles/α-fields 读取插值、Born、q0、导数 | [Kernels](Kernel-Protocol) |
| functional.cpp / compute_Omega | 电场、离子、redox、extra 积分；C 返回 NaN | [闭合](Closure-Modes) |
| poisson.cpp / solve_poisson_dirichlet | 三对角 Poisson、算术平均 εr、Dirichlet | [求解器](Continuum-Solvers) |
| stationary.cpp / solve_stationary | Picard，浓度局部平衡，ψ/α mixing，差分电容 | [求解器](Continuum-Solvers) |
| dynamic.cpp / run_dynamic | 波形、反应分裂、隐式 SG、每步 Poisson | [Redox](Redox-Model) |
| observables.cpp / compute_charge | 体积/左右边界电荷及 mismatch | [验证](Verification-And-Outputs) |
| device.cpp / map_to_ID | μ=μ0 exp(μ_alpha αbar)，I=μ Qeff(Wch/L)VD | [验证](Verification-And-Outputs) |
| verify.cpp / verify_stationary | 电荷阈值和 Ω 电压导数检查 | [验证](Verification-And-Outputs) |
| python/channelio/api.py | run、load_results、discover_pilots_kernels、run_from_pilots | 下述接口限制 |

## Python 与 PILOTS 接口的准确范围

`run()` 的可执行文件查找顺序：显式 exe、CHANNEL_EXE、本仓库 build/channel 等候选、PATH。它捕获 stdout/stderr，仅在非零退出码且 check=true 时抛异常；RunOutput 不保留成功进程的 stdout。因此 CLI 仅打印的验证失败可能不会通过 Python 返回值显现。

`discover_pilots_kernels()` 按候选文件名/glob 搜索 εr、ns、ρ_base、h_i、Δμ0_i、ω_extra、φ_ex_i；不检查单位、锚点或是否来自正确的分子模拟。缺失部分文件会落入 C++ 常量默认值。

**静态可确认的接口冲突：** `run_from_pilots(closure_mode="C")` 写入 `explicit_counterion_coupling=true`，而 C++ load_config 对 Mode C 拒绝该值，即使 redox 未启用。包装器目前不能直接通过这一配置检查；本次未运行复现。

## 两包独立与后续接口

[架构决定](Standalone-And-AI-Architecture)规定 AI 归 CHANNEL，并保留两包无 AI 独立运行。新的[PILOTS 接口审查](PILOTS-CHANNEL-Interface)指出多列表与 CHANNEL 前两列读取的差异；不能仅凭已有 run_from_pilots 函数就宣称端到端衔接已验证。

## 与理论的交集及原文

核心模块与[理论来源](CHANNEL-Theory-vNext)大体对应，但具体差异见[证据状态](Evidence-Status)，不得引用文档的对齐声明掩盖它们。

源码原文：`energy_ok = true; // treat as N/A` — verify.cpp，Mode C 分支。这是“不适用”，不是能量验证通过。

## 原始来源链接

- [src/main.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/main.cpp)
- [src/channel/config.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp)
- [python/channelio/api.py](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/channelio/api.py)
- [CMakeLists.txt](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/CMakeLists.txt)

See also: [索引](index_CHANNEL), [README](CHANNEL-README), [理论来源](CHANNEL-Theory-vNext), [Kernel 协议](Kernel-Protocol), [闭合模式](Closure-Modes), [求解器](Continuum-Solvers), [Redox 模型](Redox-Model), [验证与输出](Verification-And-Outputs), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
