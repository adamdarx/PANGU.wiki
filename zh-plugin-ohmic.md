[English](plugin-ohmic) | **中文**

# Ohmic 插件

`ohmic` 为 MHD 增加常系数 Ohmic 电阻率，依赖 `diffusion>=1.0,<2.0` 和 `fluid.mhd` 能力。

## 方程

代码在 staggered edge 上计算电流

$$
\mathbf{J}=\nabla\times\mathbf{B},
$$

并向理想 MHD 电场加入非理想项

$$
\boldsymbol{\mathcal E}_{\rm Ohm}=\eta\mathbf{J}.
$$

该 edge EMF 进入 CT curl 更新。为了保持总能量守恒，插件同时向能量通量加入对应的 Poynting 通量贡献，而不是只扩散面心磁场。

显式时间步为

$$
\Delta t_\eta=C_\eta
\min\left[\frac{1}{2\eta\sum_d(\Delta x_d)^{-2}}\right].
$$

## 输入

```

ini
<plugins>
enabled = ohmic

<plugin/ohmic>
eta = 0.001
cfl = 0.5
```

`diffusion` 会自动激活。`eta` 必须非负，`cfl` 必须位于 $(0,1]$；`eta=0` 不增加时间步限制。

## 数值位置

三个电流分量位于三类不同 edge。实现分别使用与目标 edge 共址的磁场插值，不能用一个 cell-corner 近似替代。二维和三维的横向平均也不同，这是维持 CT 拓扑一致性的必要条件。
