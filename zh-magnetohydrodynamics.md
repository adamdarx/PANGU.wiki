[English](magnetohydrodynamics) | **中文**

# Magnetohydrodynamics 与 CT

稳定 MHD package 求解 Newtonian ideal MHD，并以面心磁场和 constrained transport（CT）保持离散无散约束。它不是 GLM divergence cleaning：磁场拓扑和更新位置从设计上不同。

## 状态与磁场位置

流体守恒状态为 `[rho,rho v1,rho v2,rho v3,E]`；ideal MHD 总能量包含内能、动能和磁能：

```

text
E = p/(gamma-1) + 1/2 rho |v|^2 + 1/2 |B|^2
```

真正独立演化的是 `mhd.b_face`，三个分量分别位于各自法向 face。`mhd.b_cell` 是由相邻 face 平均得到的 derived 字段，主要用于 primitive、通量和输出。不要从 cell B 反推 restart 状态。

## CT 更新

Riemann 通量提供面电场；GS07 公式把它们组合成 edge-centered corner EMF；离散 Stokes curl 更新各面磁通。离散散度与离散 curl 的代数结构使 `div(curl E)` 抵消。AMR 时还需要 face prolongation/restriction 与 edge EMF correction。

## 数值选项

- EOS：ideal/adiabatic、isothermal；
- 重构：DC、PLM、PPM4、PPMC；
- Riemann：LLF、HLLE、HLLD（均有 ideal/isothermal 路径）；
- 稳定性：密度/压力 floor、MHD FOFC；
- 维度：x1/x2/x3 通量和 1D/2D/3D corner EMF kernel。

## 输入骨架

```

ini
<mhd>
eos = ideal
gamma = 1.6666666666666667
reconstruct = plm
rsolver = hlle
cfl = 0.3
density_floor = 1.0e-12
pressure_floor = 1.0e-12
fofc = true
nscalars = 0
```

## 输出与诊断

常用字段：`mhd.cons`、`mhd.prim`、`mhd.b_face`、`mhd.b_cell`、`mhd.divb`、`mhd.fofc`。history 除质量/动量/能量外提供 `mhd_max_abs_divb`。

## 正确性检查

MHD 运行至少检查：密度/压力有限且为正；`divB` 极低；能量和边界通量一致；已知测试问题波结构合理；分辨率提高时误差收敛。仅有低 `divB` 不足以证明 Riemann、EOS 或初值正确。

入门：[Brio–Wu 教程](zh-run-an-mhd-example)；原理：[受限输运 CT](zh-constrained-transport)。
