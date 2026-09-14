---
type: source-summary
up: "[[index_CHANNEL]]"
tags: [channel, baseline-2026-09-14]
source:
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/README.md"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/README.md"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/examples/constant_simple.ini"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/CMakeLists.txt"
---

# CHANNEL README：范围与使用接口

README 将 CHANNEL 定义为接收分子 kernels 的一维连续介质模拟器；这里保留的是项目自述及其与实现的对应关系。

## 来源与贡献

来源：仓库 README.md、python/README.md；作者未在 README 中单独署名，归属 CHANNEL 仓库。版本与审查范围见[证据状态](Evidence-Status)。README 的能力描述是来源声明，不自动构成实验验证。

研究链条为 MD/CG/实验提供 profiles/kernels → 连续介质电静力学与离子热力学/输运 → 可选 redox → 可选 OECT 电流映射。CHANNEL 不生成分子 kernels。1D、外部 kernel 依赖和 CLI 优先的安装范围是明确边界。

## 方法与接口

- 模型：Poisson、PNP 型多离子输运、Scharfetter–Gummel 离散、可选 redox、closure A/B/C；见[闭合模式](Closure-Modes)、[求解器](Continuum-Solvers)。
- 构建：CMake ≥ 3.16、C++17、pkg-config、json-c，可选 OpenMP。CMake 创建 channel_core 和 channel，但 install 只安装 CLI。这里是构建配置事实，本次未重新编译。
- CLI：`channel --config examples/constant_simple.ini`。实际输出位于配置 output_dir 下的 `stationary/` 和/或 `dynamic/`，根目录保存 `config_used.ini`；参见[关键代码](CHANNEL-Code)。
- Python：`channelio.run()` 启动 C++ 程序并解析 JSON；`run_from_pilots()` 根据文件名探测 kernels 并写 INI，不是分子模拟器或严格 PILOTS schema 验证器。

## 随附示例的准确范围

以下全部是 examples/constant_simple.ini 的输入值，**不是测量结果**：T=298.15 K，d=1e-7 m，200 cells，VG=0.01 V，εr=εr_res=78，ns=0 m⁻³，ρ_base=0 C m⁻³。Na/Cl 价数分别 +1/−1，Born 半径均 1.8e-10 m，D 分别 1.33e-9/2.03e-9 m² s⁻¹，c_res 均 1e23 m⁻³，均 mobile=true。稳态 max_iter=500、tol=1e-8、damping=0.5；feedback=false、dynamic=false、verify=true。未指定 closure，加载后默认 A；未启用 redox，未启用电容估算。

该示例不能覆盖有状态 kernels、redox、瞬态、Mode B/C 或器件准确性。

## 与项目的交集

它提供首次运行入口和能力清单；研究汇报须继续查[验证与输出](Verification-And-Outputs)和[证据状态](Evidence-Status)。SAI fellowship 的 proposal、目标与验收标准不在本次来源中，不能从 README 推断。

## 值得保留的原文

“CHANNEL does **not** generate nanoscale kernels by itself” — README，Overview。

## 原始来源链接

- [README.md](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/README.md)
- [python/README.md](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/README.md)
- [examples/constant_simple.ini](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/examples/constant_simple.ini)
- [CMakeLists.txt](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/CMakeLists.txt)

See also: [索引](index_CHANNEL), [理论来源](CHANNEL-Theory-vNext), [关键代码](CHANNEL-Code), [Kernel 协议](Kernel-Protocol), [闭合模式](Closure-Modes), [求解器](Continuum-Solvers), [验证与输出](Verification-And-Outputs), [证据状态](Evidence-Status). [Home_CHANNEL](Home_CHANNEL).
