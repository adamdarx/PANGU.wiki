**English** | [中文](zh-problem-generator-reference)

# Problem-generator reference

| `problem_id` | Package | Purpose |
|---|---|---|
| `advection` | Advection | Scalar advection and analytic error |
| `hydro_advection` | Hydro | Density/scalar advection |
| `sod` | Hydro | Sod shock tube |
| `linear_wave` | Hydro | Small-amplitude wave and analytic error |
| `blast` | Hydro | Strong pressure blast and AMR |
| `kh` | Hydro | Kelvin–Helmholtz instability |
| `rt` | Hydro | Rayleigh–Taylor instability |
| `mhd_shock`, `brio_wu` | MHD | MHD shock tube |
| `cpaw` | MHD | Circularly polarized Alfvén wave |
| `field_loop` | MHD | Magnetic field-loop advection |
| `orszag_tang` | MHD | Orszag–Tang vortex |

The `<problem>` schema is a union of keys used by several generators; a valid key may still be irrelevant to the selected problem. Use canonical inputs and current pgen source as the authority. Single-rank final CSV uses standard names; MPI diagnostics may use rank suffixes, while general parallel analysis should use HDF5. Relativistic, Z4c, and radiation sets are under `input/relativity/`, `input/numerical_relativity/`, and `input/radiation/`.
