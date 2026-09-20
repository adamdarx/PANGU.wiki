**English** | [中文](zh-plugin-radiation-transport)

# Radiation Transport plugin

`radiation_transport` evolves radiation intensity over discrete angular directions and constructs radiation energy and flux moments by angular integration. It currently requires Minkowski geometry and Hydro, and rejects MHD and `radiation_cooling`.

For direction $a$ with intensity $I_a$ and solid-angle weight $w_a$,

$$
E_r=\sum_a w_a I_a,\qquad
F_r^i=\sum_a w_a n_a^i I_a.
$$

`radiation.intensity` is an independent variable with flux, ghost, AMR, and restart metadata. `radiation.moments` is derived from intensity. Each RK stage computes angular transport fluxes, AMR flux correction, conservative intensity update, an optional beam source, fluid update, and radiation-fluid coupling. With `fixed_fluid=true`, the fluid state is carried without a conservative fluid update.

```ini
<plugins>
enabled = radiation_transport

<radiation>
nlevel = 2
rotate_geo = true
angular_fluxes = false
reconstruct = plm
rad_source = true
fixed_fluid = false
affect_fluid = true
power_opacity = false
kappa_a = 0.0
kappa_s = 0.0
kappa_p = 0.0
arad = 1.0
```

The selected reconstruction must declare radiation-transport support in the registry. `angular_fluxes=true` is not implemented and is rejected during initialization.

```ini
<radiation>
beam_source = true
dii_dt = 1.0

<problem>
pos_1 = 0.0
pos_2 = 0.0
pos_3 = 0.0
dir_1 = 1.0
dir_2 = 0.0
dir_3 = 0.0
width = 0.1
spread = 5.0
```

Beam rate must be nonnegative, width positive, and opening angle in $(0,360]$ degrees. Beam, shadow, and hohlraum problem generators remain in `src/pgen/`; the plugin supplies transport capability rather than physical problems.
