[English](output-field-reference) | **中文**

# 输出字段参考

## Advection

| 字段 | 拓扑 | 类型 | 分量 |
|---|---|---|---|
| `advection.field` | Cell | Independent/Restart/WithFluxes | 标量 |

## Hydro

| 字段 | 拓扑 | 类型 | 分量 |
|---|---|---|---|
| `hydro.cons` | Cell | Independent/Restart/WithFluxes | density, momentum_density_1/2/3, ideal 时 total_energy_density，随后 scalar_density_N |
| `hydro.prim` | Cell | Derived | density, velocity_1/2/3, ideal 时 pressure，随后 scalar_N |
| `hydro.fofc` | Cell | Derived/OneCopy | FOFC flag |

等温 Hydro 的基础分量数为 4，理想模式为 5；再加 `nscalars`。

## MHD

| 字段 | 拓扑 | 类型 | 分量/用途 |
|---|---|---|---|
| `mhd.cons` | Cell | Independent/Restart/WithFluxes | 与 Hydro fluid conserved 相同 |
| `mhd.prim` | Cell | Derived | density, velocity, pressure/标量 |
| `mhd.b_face` | Face | Independent/Restart/WithFluxes | B1/B2/B3，真正 CT 状态 |
| `mhd.b_cell` | Cell | Derived | `B1`,`B2`,`B3` |
| `mhd.divb` | Cell | Derived/OneCopy | 离散磁场散度 |
| `mhd.fofc` | Cell | Derived/OneCopy | FOFC flag |
| `mhd.cell_emf` | Cell | Derived scratch | 3 个 cell EMF |
| `mhd.face_emf` | Cell | Derived scratch | 六个面横向 EMF |

通常不需要输出 EMF scratch；它们用于算法诊断。

## History 名称

Hydro：`hydro_mass`、`hydro_momentum_1..3`、ideal `hydro_energy`、`hydro_fofc_cells`。

MHD：对应 `mhd_*`，另外 `mhd_max_abs_divb`。

## 问题 CSV

Hydro：`x,y,z,density,velocity1,velocity2,velocity3,pressure`。

MHD：上述列加 `B1,B2,B3,divB`（以实际表头为准）。
