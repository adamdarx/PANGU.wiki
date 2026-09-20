**English** | [中文](zh-output-field-reference)

# Output-field reference

| Field | Topology | Role |
|---|---|---|
| `advection.field` | Cell | Independent scalar with flux and restart |
| `hydro.cons` | Cell | Independent conserved fluid state |
| `hydro.prim` | Cell | Derived density, velocity, pressure/scalars |
| `hydro.fofc` | Cell | Derived FOFC flag |
| `mhd.cons` | Cell | Independent conserved fluid state |
| `mhd.prim` | Cell | Derived primitive state |
| `mhd.b_face` | Face | Independent CT magnetic field |
| `mhd.b_cell` | Cell | Derived B1/B2/B3 |
| `mhd.divb` | Cell | Derived discrete divergence |
| `mhd.fofc` | Cell | Derived FOFC flag |

Ideal Hydro/MHD includes total energy; isothermal state does not. History includes mass, momentum, ideal energy, FOFC cell counts, and for MHD `mhd_max_abs_divb`. Inspect actual CSV headers before analysis.
