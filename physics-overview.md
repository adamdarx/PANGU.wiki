**English** | [中文](zh-physics-overview)

# Physics overview

PANGU selects relativity and geometry at build time, selects a problem through `problem_id` at runtime, and enables optional physics through plugins.

| System | Main capabilities |
|---|---|
| Newtonian HD | Ideal/isothermal EOS, passive scalars, source terms, AMR, FOFC |
| Newtonian MHD | Ideal/isothermal EOS, face-centered CT, cell/face magnetic fields, FOFC |
| SRHD/SRMHD | Shocks, linear waves, and relativistic state recovery |
| Fixed-background GR | GRHD/GRMHD with dynamic CKS or static MKS geometry |
| Dynamical spacetime | Z4c/SYNC GRHD/GRMHD, TOV, punctures, and AMR |

## Build-time assembly

```text
PHYSICS=sr

PHYSICS=gr, METRIC=cks, MODE=dynamic
PHYSICS=gr, METRIC=mks, MODE=static
PHYSICS=gr, METRIC=z4c, MODE=sync
```

Build-time assembly places concrete Geometry, primitive-recovery, Riemann-solver, and timestep-estimator types directly in GPU kernels. Runtime input cannot turn an SR executable into a GR executable.

Diffusion, Ohmic resistivity, viscosity, electron heating, and both radiation backends are described in the [plugin system](plugins). A plugin can run only if it was compiled into the executable and its required physics capabilities are present.
