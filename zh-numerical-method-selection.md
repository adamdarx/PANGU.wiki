[English](numerical-method-selection) | **中文**

# 数值方法选择

数值方法由重构、Riemann 求解器、时间积分器、CFL 和稳定性修正共同决定。先从正式输入中的稳健组合开始，再用分辨率扫描、守恒和约束检查评价更高阶方案。输入值保持小写，算法名称在文档中写作 DC、PLM、PPM、PPMC、WENO-Z、LLF、HLLE、HLLC、HLLD。

## 重构方法

| 算法 | 配置值 | 特点 | 建议用途 |
|---|---|---|---|
| DC | `dc` | 一阶、耗散最大 | 调试强间断和建立基线 |
| PLM | `plm` | 受限线性、二阶 | 通用起点 |
| PPM | `ppm` | 更宽模板、低耗散 | 平滑结构和高分辨率计算 |
| PPMC | `ppmc` | 独立的 PPM 变体 | 需要对应离散形式的 Newtonian Hydro 或 SRHD |
| WENO-Z | `wenoz` | 非线性高阶权重 | 同时包含平滑区和复杂间断的问题 |

PPM 与 PPMC 并非别名；`ppm4` 只是 PPM 的兼容配置值。高阶方法需要足够 ghost zone，并且必须通过目标问题的收敛测试。

## Riemann 求解器

- LLF 最耗散且路径简单，适合调试和 FOFC 回退。
- HLLE 只使用外侧波速，适合作为各物理系统的稳健起点。
- HLLC 恢复 Hydro 接触波，只适用于非等温 Newtonian Hydro。
- Roe 使用特征分解，适用于 Newtonian Hydro，并在非法候选状态附近回退。
- HLLD 恢复更多 MHD 波结构，适用于 Newtonian MHD。

相对论 Hydro 与 MHD 使用 LLF 或 HLLE。完整适用矩阵见[数值方法参考](zh-numerical-method-reference)。

## FOFC、floor 与 CFL

`fofc=true` 检查高阶候选更新；若预测密度或压力非法，就把相邻面替换为 DC 与 LLF 通量。密度和压力 floor 保证恢复状态可用。它们频繁触发时，应检查初值、边界、分辨率和 CFL，而不是继续提高 floor 掩盖问题。

推荐从 `plm + hlle + rk2` 开始。确认守恒、约束和分辨率收敛后，再换用 PPM、WENO-Z、HLLC 或 HLLD。切换构建时 `ESTIMATOR` 也会改变时间步序列，比较结果时必须记录该选项。
