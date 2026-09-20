**English** | [中文](zh-hydrodynamics)

# Newtonian hydrodynamics

PANGU's Hydro package solves the inviscid compressible Euler equations with ideal/adiabatic or isothermal EOS, passive scalars, constant acceleration, FOFC, and density-gradient AMR.

## Evolved variables

```text
U = [rho, rho v1, rho v2, rho v3, E]
E = p/(gamma-1) + 1/2 rho |v|^2
```

The primitive state is `[rho,v1,v2,v3,p]`. Isothermal mode omits total energy and uses `p = rho c_s^2`. Passive scalars evolve as conserved scalar densities and are represented as bounded mass fractions in primitive form.

## Numerical methods

- Reconstruction: DC, PLM, PPM (`ppm`/`ppm4`), PPMC (`ppmc`), and WENO-Z.
- Riemann solvers: LLF, HLLE, HLLC, and Roe.
- Timestep: CFL based on `|v|+c_s` in each direction.
- Robustness: density/pressure floors; FOFC replaces faces adjacent to an invalid candidate cell with DC and LLF fluxes.
- AMR: normalized density-gradient criterion.

Isothermal mode supports LLF, HLLE, and Roe, but not HLLC.

```ini
<hydro>
physics = newtonian
eos = ideal
gamma = 1.4
reconstruct = plm
rsolver = hlle
cfl = 0.4
density_floor = 1.0e-12
pressure_floor = 1.0e-12
fofc = true
nscalars = 0
```

`physics` must agree with the build-time assembly. Common fields are `hydro.cons`, `hydro.prim`, and `hydro.fofc`. The core package has no self-gravity or reaction network; thermal diffusion, viscosity, and radiation transport are plugins.

Start with the [Sod tutorial](sod-shock-tube).
