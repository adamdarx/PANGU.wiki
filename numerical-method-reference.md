**English** | [中文](zh-numerical-method-reference)

# Numerical-method reference

Configuration values are lowercase; algorithm names are uppercase.

| Algorithm | Input | Newtonian ghost | Relativistic ghost | Main support |
|---|---|---:|---:|---|
| DC | `dc` | 2 | 2 | Hydro, selected MHD paths, radiation transport |
| PLM | `plm` | 2 | 2 | Hydro, MHD, relativistic fluids, passive and radiation transport |
| PPM | `ppm`, `ppm4` | 3 | 4 | Hydro, MHD, SRHD, SRMHD |
| PPMC | `ppmc` | 3 | 3 | Newtonian Hydro, SRHD |
| WENO-Z | `wenoz` | 3 | 3 | Hydro, MHD, SRHD, SRMHD |

| Physics | Riemann solvers |
|---|---|
| Newtonian Hydro | LLF, HLLE, HLLC, Roe |
| Newtonian MHD | LLF, HLLE, HLLD |
| SRHD/GRHD | LLF, HLLE |
| SRMHD/GRMHD | LLF, HLLE |

Isothermal closure rejects HLLC. FOFC uses DC and LLF. Reproducibility also requires recording the integrator, CFL, and build-time `ESTIMATOR`; `light` and `wave` generate different timestep sequences.
