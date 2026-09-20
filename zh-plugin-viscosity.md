[English](plugin-viscosity) | **中文**

# Viscosity 插件

`viscosity` 为 Hydro 或 MHD 增加常系数各向同性运动黏性，依赖 `diffusion>=1.0,<2.0` 与 `fluid` 能力。

## 方程

黏性应力采用

$$
\tau_{ij}=\rho\nu\left(\partial_i v_j+\partial_j v_i
-\frac{2}{3}\delta_{ij}\nabla\cdot\mathbf v\right),
$$

动量通量增加 $-\tau_{ij}$，总能量通量增加 $-v_j\tau_{ij}$。速度梯度在 face 邻域离散并作为额外扩散通量累加到流体通量。

时间步使用与扩散方程相同的维数相关上限：

$$
\Delta t_\nu=C_\nu
\min\left[\frac{1}{2\nu\sum_d(\Delta x_d)^{-2}}\right].
$$

## 输入

```

ini
<plugins>
enabled = viscosity

<plugin/viscosity>
nu = 0.01
cfl = 0.5
```

`nu` 必须非负，`cfl` 必须位于 $(0,1]$。同时启用 Ohmic 时二者共享 diffusion 基础，但分别贡献通量和时间步上限。
