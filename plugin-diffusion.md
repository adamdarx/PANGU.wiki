**English** | [中文](zh-plugin-diffusion)

# Diffusion plugin

`diffusion` is the base diffusion-operator plugin and can independently provide constant-coefficient thermal diffusion. Ohmic and viscosity reuse its flux assembly and timestep contract through versioned dependencies.

It adds

$$
\partial_t E = \nabla\cdot(\alpha\nabla T),
$$

where $\alpha\ge0$ is `plugin/diffusion/alpha`. Face fluxes use a centered difference between adjacent cell temperatures and are accumulated after fluid fluxes. The current `unsplit` integrator places diffusive and hyperbolic fluxes in the same conservative update.

$$
\Delta t_{\rm diff}=C_{\rm diff}
\min\left[\frac{1}{2\alpha\sum_d(\Delta x_d)^{-2}}\right].
$$

No timestep restriction is added when $\alpha=0$.

```ini
<plugins>
enabled = diffusion

<plugin/diffusion>
integrator = unsplit
alpha = 0.01
cfl = 0.5
```

`integrator` currently accepts only `unsplit`; `alpha` must be nonnegative and `cfl` must lie in $(0,1]$. RKL2 has not been connected to the new Driver extension.
