---
type: reference
up: "[[index_CHANNEL]]"
source:
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterInsertionProfiles.cpp"
  - "https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/channelio/api.py"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/io.cpp"
  - "https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp"
---

# PILOTS → CHANNEL 接口契约与当前差距

两包通过物理含义明确的数据接口衔接；本页记录已有读取行为与建议的验收条件，不宣称转换器已实现。

## 当前实现

CHANNEL `discover_pilots_kernels()` 以 `epsr.dat`、`hi_<species>.dat`、`delta_mu0_<species>.dat` 等文件名/glob 查找候选，并不解析 PILOTS 的 results.json。`run_from_pilots()` 写 INI 后调用 CHANNEL。

PILOTS 插入表的开头是 bin、coord_lo_frac、coord_hi_frac、coord_center_frac、coord_center_mean，物理值在后续具名列。CHANNEL 普通 Profile1D 只读取每行前两个数字；FieldZAlpha 则要求 alpha header 和 z f(alpha...) 网格。因此**改名或直接拖放原表不能构成正确的格式转换**。

## 必须固定的映射

| 内容 | 协议要求／当前差距 |
|---|---|
| 数据身份 | 按 results.json 的 measure instance/type、列名和参数选择，不只靠文件名 |
| 坐标 | 指定原点、方向、halfcell/recenter、厚度与长度单位；不能把 bin 当 z |
| 介电 | 明确 TOTAL_BG 与场方向分量；背景极化代理不是完整导电响应 |
| q0 A | 明确 hard accessibility 与 conditional charge-off 的分解，避免 hard 重复计入 |
| q0 B | 使用包含 hard 的 full charge-off，CHANNEL 设 h=1；参考态应与 A 一致 |
| 能量 | 明确 PILOTS 的 β 与模拟能量单位，转换到 CHANNEL 要求的单位；能量与无量纲 φ_ex 不能互换 |
| 物种 | 明确名称、价态、浓度、D、Born 半径等；缺失或不适用要显式报告 |
| 不确定性 | 记录估计方法、有效采样和适用域；跨帧 SEM 不自动等于独立样本误差 |
| 可移植性 | 包内相对路径、来源 commit、输入/配置指纹；避免绑定某台电脑绝对路径 |

## 实际限制

- 发现不到文件时会返回空路径，部分输入可在 C++ 中退回常数。生产衔接应区分明确选择常数基线和意外漏文件。
- Mode C 包装器目前写 `explicit_counterion_coupling=true`，C++ 配置拒绝该组合；这是现有快照中的静态冲突，不是本次修复。
- 文件读取/插值能运行不代表 reservoir 锚点、物种、单位和物理范围已经验证。
- PILOTS 分别归一化 h/full/conditional 时，相对量的分解与绝对因子恒等式不是同一项检查。

## 衔接验收

先建立不含 AI 的小型、显式列映射算例：选取真实输出 → 转换 → 校验 → CHANNEL。记录两包 commit、输入与转换配置，验证单位换算、恒定 profile、边界/参考态以及缺失字段的错误行为。随后让 CHANNEL 内的可选 AI 接入同一物理协议；不将学习模型定义为必需中间层。

本轮只完成接口审查和知识库记录，尚未执行上述端到端算例。职责由[独立运行与 AI 归属](Standalone-And-AI-Architecture)规定，证据边界见[证据状态](Evidence-Status)。

关联：[ PILOTS 接口页](https://github.com/haoyuwu97/PILOTS/wiki/PILOTS-CHANNEL-Interface)。

## 来源

- [PILOTS/src/measures/RegisterInsertionProfiles.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterInsertionProfiles.cpp)
- [PILOTS/src/measures/RegisterDielectric.cpp](https://github.com/haoyuwu97/PILOTS/blob/8a76891531a342b61b041b243efec33166e9453f/src/measures/RegisterDielectric.cpp)
- [CHANNEL/python/channelio/api.py](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/python/channelio/api.py)
- [CHANNEL/src/channel/io.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/io.cpp)
- [CHANNEL/src/channel/config.cpp](https://github.com/haoyuwu97/CHANNEL/blob/5ebf04826429dcb0b543dde7c210afc4b69555f1/src/channel/config.cpp)

See also: [主页](Home_CHANNEL), [索引](index_CHANNEL).

关联阅读：[CHANNEL-Code](CHANNEL-Code)。
