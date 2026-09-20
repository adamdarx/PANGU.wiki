**English** | [中文](zh-magnetohydrodynamics)

# Magnetohydrodynamics and CT

The MHD package solves Newtonian ideal MHD and uses face-centered magnetic fields with constrained transport (CT). This differs structurally from GLM divergence cleaning.

```text
E = p/(gamma-1) + 1/2 rho |v|^2 + 1/2 |B|^2
```

`mhd.b_face` is independently evolved. `mhd.b_cell` is derived by averaging neighboring faces for primitive recovery, fluxes, and output; it must not be used to reconstruct restart state.

Riemann fluxes provide face electric fields. GS07 combines them into edge-centered corner EMFs, and a discrete Stokes curl updates face fluxes. Matching divergence and curl operators make `div(curl E)` cancel. AMR also requires compatible face prolongation/restriction and edge-EMF correction.

- EOS: ideal/adiabatic or isothermal.
- Reconstruction: DC, PLM, PPM, PPMC, and WENO-Z as allowed by the registry.
- Riemann solvers: LLF, HLLE, and HLLD.
- Robustness: density/pressure floors and MHD FOFC.

```ini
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

Common fields include `mhd.cons`, `mhd.prim`, `mhd.b_face`, `mhd.b_cell`, `mhd.divb`, and `mhd.fofc`. Validate positivity, `divB`, energy and boundary fluxes, known wave structure, and convergence. Small `divB` alone is insufficient.

See the [Brio–Wu tutorial](run-an-mhd-example) and [constrained transport](constrained-transport).
