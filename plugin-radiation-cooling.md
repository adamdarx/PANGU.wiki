**English** | [中文](zh-plugin-radiation-cooling)

# Radiation Cooling plugin

`radiation_cooling` provides covariant target-thickness cooling for fixed-background GRMHD. It owns its source term, diagnostics, accumulated energy, and restart fields, and conflicts with `electron` and `radiation_transport`.

$$
\Omega=\frac{1}{r^{3/2}+a},\qquad
u_{\rm target}=\frac{\rho\,[h(r\Omega)]^2}{\gamma-1},\qquad
t_{\rm cool}=\frac{\beta_{\rm cool}}{\Omega}.
$$

Only internal energy above the target is removed. With proper stage time $\Delta\tau=\Delta t/u^t$,

$$
f=1-\exp\left[-R(t)\frac{\Delta\tau}{t_{\rm cool}}\right],
$$

where $R=x^2(3-2x)$ and $x$ is `(time-start_time)/ramp_time` clamped to $[0,1]$. The covariant source is $S_\nu=-\Lambda u_\nu$, giving

$$
\Delta U_\nu=-\sqrt{-g}\,\Delta u\,u^t u_\nu.
$$

A C2P recoverability check limits the update before it is applied.

```ini
<plugins>
enabled = radiation_cooling

<radiation>
model = target_thickness
h_target = 0.1
beta_cool = 0.6283185307179586
start_time = 0.0
ramp_time = 100.0
rho_min = 1.0e-6
sigma_max = 10.0
bound_only = true
track_energy = true
```

The plugin skips excised, low-density, highly magnetized, unbound, or already-cold cells. `radiation.cooling_mask` records the reason, and accumulated removed energy is restartable.
