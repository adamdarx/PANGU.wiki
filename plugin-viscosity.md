**English** | [中文](zh-plugin-viscosity)

# Viscosity plugin

`viscosity` adds constant-coefficient isotropic kinematic viscosity to Hydro or MHD. It requires `diffusion>=1.0,<2.0` and the `fluid` capability.

$$
\tau_{ij}=\rho\nu\left(\partial_i v_j+\partial_j v_i
-\frac{2}{3}\delta_{ij}\nabla\cdot\mathbf v\right).
$$

Momentum flux gains $-\tau_{ij}$ and total-energy flux gains $-v_j\tau_{ij}$. Face-neighborhood velocity gradients form an additional diffusive flux. The explicit limit is

$$
\Delta t_\nu=C_\nu
\min\left[\frac{1}{2\nu\sum_d(\Delta x_d)^{-2}}\right].
$$

```ini
<plugins>
enabled = viscosity

<plugin/viscosity>
nu = 0.01
cfl = 0.5
```

`nu` must be nonnegative and `cfl` must lie in $(0,1]$. When Ohmic is also enabled, both plugins share the diffusion base but contribute separate fluxes and timestep limits.
