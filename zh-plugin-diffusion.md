[English](plugin-diffusion) | **中文**

# Diffusion 插件

`diffusion` 是扩散算子的基础插件，也可以独立提供常系数标量热扩散。Ohmic 与 viscosity 通过版本化依赖复用它的通量装配和时间步契约。

## 方程与离散

对守恒能量施加

$$
\partial_t E = \nabla\cdot(\alpha\nabla T),
$$

其中 $\alpha\ge0$ 是 `plugin/diffusion/alpha`。面通量使用相邻 cell 温度的一阶中心差分，并在流体通量之后累加。当前积分器为 `unsplit`：扩散通量与双曲通量进入同一守恒更新。

显式稳定时间步逐 cell 取

$$
\Delta t_{\rm diff}=C_{\rm diff}
\min\left[\frac{1}{2\alpha\sum_d(\Delta x_d)^{-2}}\right].
$$

$\alpha=0$ 时插件不增加时间步限制。

## 输入

```

ini
<plugins>
enabled = diffusion

<plugin/diffusion>
integrator = unsplit
alpha = 0.01
cfl = 0.5
```

| 参数 | 默认值 | 约束 |
|---|---:|---|
| `integrator` | `unsplit` | 当前仅接受 `unsplit` |
| `alpha` | `0` | $\alpha\ge0$ |
| `cfl` | `0.5` | $0<C\le1$ |

RKL2 尚未接入新的 Driver extension，因此不能在输入中选择。Wiki 不把历史实现描述为当前能力。
