[English](checking-conservation) | **中文**

# 检查守恒量

有限体积更新在内部 face 上使用成对通量，但域内总量是否恒定还取决于物理边界和源项。守恒检查应比较离散收支，而不只是 `final-initial`。

## 无源周期盒

周期边界下所有 boundary face 也成对连接。质量、动量和总能量的变化应接近浮点与离散修正误差。可从 history 计算相对漂移：

```

text
relative drift = |Q(t)-Q(0)| / max(|Q(0)|, Q_scale)
```

近零初值不能直接作分母，应给物理尺度 `Q_scale` 或使用绝对误差。

## Outflow/reflecting

Outflow 允许通量穿过边界；reflecting 通常抑制法向质量通量，但会通过壁面压力改变域内动量。Sod 的 x 动量从 0 增至约 0.18 并不违反局部守恒。

## 源项

常加速度、冷却、加热和耗散源会显式改变动量或能量。检查时把时间积分的源贡献纳入预算。若没有直接 history，使用场快照体积积分并计算理论源积分。

## AMR 与体积权重

AMR 不能把粗 cell 与覆盖它的细 cell 同时计入。使用每个 active block 的 cell volume，并避免重叠层双重计数。Parthenon history callback 在 active MeshData 上做体积加权规约。

## MHD 还要检查什么

- 总能量包含磁能；
- `mhd_max_abs_divb` 约束；
- face B 的净磁通；
- AMR interface 和 restart 前后约束连续性。

## 推荐报告

记录初值、终值、最大绝对/相对漂移、边界类型、源项、FOFC/floor 活动、网格和时间跨度。只有在边界/源收支无法解释残差时，才把它归为数值守恒误差。
