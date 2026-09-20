[English](primitive-and-conserved-variables) | **中文**

# 原始变量与守恒变量

物理直觉常用密度、速度、压力和磁场；守恒更新则使用密度、动量密度和总能量。PANGU 同时保存或派生两种表示。

## Hydro

理想气体 primitive：

```

text
W = [rho, v1, v2, v3, p]
```

conserved：

```

text
U = [rho, rho v1, rho v2, rho v3, E]
E = p/(gamma-1) + 1/2 rho |v|^2
```

等温 Hydro 不演化 `E`，primitive 也不存独立压力；压力由 `rho c_s²` 得到。被动标量在 primitive 中是质量分数，在 conserved 中是 `rho × fraction`。

## MHD

ideal MHD 总能量增加磁能 `|B|²/2`。流体 `mhd.cons` 仍是 cell-centered；磁场的独立状态 `mhd.b_face` 位于 face。`mhd.b_cell` 是相邻 face 平均后的 derived 量。

## Independent 与 Derived

- Independent：时间推进、边界交换和 restart 的真实状态；
- Derived：从 independent 计算，用于通量、诊断或输出。

Hydro 中 `hydro.cons` independent，`hydro.prim` derived。MHD 中 `mhd.cons` 与 `mhd.b_face` independent，`mhd.prim`、`mhd.b_cell`、`mhd.divb` derived。

## 状态恢复与 floor

conserved-to-primitive 先检查密度，再用动量除以密度得到速度，最后从总能量减去动能（MHD 还减磁能）得到压力。若密度/压力低于 floor，PANGU 修正状态以保持有限且为正。

频繁 floor 修改意味着数值解接近不可解析区域。它可能保护程序不崩溃，却也改变守恒与物理，应通过 history、输出和专门计数诊断，而不是忽略。

字段表见[输出字段参考](zh-output-field-reference)。
