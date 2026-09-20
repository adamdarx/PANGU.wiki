**English** | [中文](zh-explicit-time-integrators)

# Explicit time integrators

Spatial discretization produces $dU/dt=L(U)$. Explicit Runge–Kutta methods evaluate $L$ in several stages without a global implicit solve, making them parallel but subject to CFL and diffusion limits.

Heun RK2 can be written as

```text
U*      = U^n + dt L(U^n)
U^{n+1} = 1/2 U^n + 1/2 [U* + dt L(U*)]
```

PANGU uses Parthenon's low-storage coefficients and `base/current/next/dUdt` containers. Within a stage it computes fluxes, optionally applies FOFC, performs multiblock/AMR correction, evaluates cell divergence and the MHD face curl, combines stage states, exchanges boundaries, applies sources, refreshes derived fields, and on the final stage estimates the next timestep and AMR tags.

Stable input files generally use `rk2`. Parthenon recognizes RK1, VL2, RK3, RK4, and RK34, but recognition does not mean every PANGU physics combination has been validated with that integrator. Time and space order must be evaluated together.
