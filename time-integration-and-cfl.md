**English** | [中文](zh-time-integration-and-cfl)

# Time integration and CFL

PANGU advances explicit stages with Parthenon's MultiStageDriver.

```ini
<parthenon/time>
integrator = rk2
tlim = 0.2
nlim = 10000
```

A run stops at physical time `tlim` or cycle limit `nlim`; production inputs should set both. Hydro uses `<hydro>/cfl` and MHD uses `<mhd>/cfl`. The stability scale is approximately

```text
dt ~ CFL × cell_size / maximum_characteristic_speed
```

Multiple dimensions combine directional propagation rates. Begin with values used by canonical inputs—typically 0.25–0.4 for Hydro and 0.3 in MHD examples. Keep CFL, grid, methods, and stopping conditions fixed for strict comparisons. Repeatedly reducing CFL should not replace diagnosis of bad initial or boundary data.

Canonical inputs mostly use RK2. Parthenon also recognizes RK1, VL2, RK3, RK4, and RK34, but each physics combination needs its own regression and convergence validation. Test scripts may set `parthenon/time/dt_force` for deterministic continuous-versus-restart checks; a forced step above the stability limit is unsafe for production.
