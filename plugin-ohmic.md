**English** | [中文](zh-plugin-ohmic)

# Ohmic plugin

`ohmic` adds constant-coefficient Ohmic resistivity to MHD. It requires `diffusion>=1.0,<2.0` and the `fluid.mhd` capability.

$$
\mathbf{J}=\nabla\times\mathbf{B},\qquad
\boldsymbol{\mathcal E}_{\rm Ohm}=\eta\mathbf{J}.
$$

The edge-centered nonideal EMF enters the CT curl update. The corresponding Poynting contribution is also added to the energy flux, preserving total-energy accounting instead of diffusing only the face magnetic field.

$$
\Delta t_\eta=C_\eta
\min\left[\frac{1}{2\eta\sum_d(\Delta x_d)^{-2}}\right].
$$

```ini
<plugins>
enabled = ohmic

<plugin/ohmic>
eta = 0.001
cfl = 0.5
```

`diffusion` activates automatically. `eta` must be nonnegative, and `cfl` must lie in $(0,1]$. The three current components occupy different edge topologies; each uses magnetic-field interpolation colocated with its target edge.
