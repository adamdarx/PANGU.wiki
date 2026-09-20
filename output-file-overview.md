**English** | [中文](zh-output-file-overview)

# Output-file overview

| Type | Typical name | Purpose |
|---|---|---|
| Standard output | `run.log` | Cycle/time/dt, Mesh, performance, warnings |
| History | `*.hst` | Global reductions and time histories |
| Field data | `*.phdf` | Multiblock fields and metadata |
| XDMF | `*.xdmf` | Visualization description for HDF5 |
| Restart | `*.rhdf` | Independent state, Mesh, input, and time |
| Hydro/MHD CSV | `pangu-*-final.csv` | Lightweight final-state diagnostics |
| Error file | `pangu-*-errors.dat` | Analytic error norms |

Use metadata `Time` and `NCycle` rather than assuming the lexically last filename has the latest physical time. Give each experiment its own run directory to prevent appended history or overwritten output. Use history for global conservation, CSV for small canonical problems, HDF5 for spatial and multidimensional analysis, and restart files only for resuming a run.
