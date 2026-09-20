**English** | [中文](zh-initial-and-boundary-conditions)

#Initial and boundary conditions

The problem generator sets the initial value for each cell/face at `time=0`; the boundary conditions maintain the domain edge state in the ghost exchange of each subsequent stage. Correct initial values ​​with error bounds will still result in incorrect simulations.

## Currently commonly used boundaries

| Name | Meaning | FAQ |
|---|---|---|
| `periodic` | inner and outer are connected to each other | advection, linear wave, KH, field loop |
| `outflow` | Zero gradient outflow | Sod, Brio–Wu shock tube |
| `reflecting` | The normal component is processed according to the reflection rules | The upper and lower boundaries of RT |

PANGU registered Parthenon default reflecting boundary. Periodic boundaries must be set in pairs, and one side cannot be periodic and the other non-periodic in the same direction.

```ini
ix1_bc = outflow
ox1_bc = outflow
ix2_bc = periodic
ox2_bc = periodic
```


`ix1` is inner x1, `ox1` is outer x1. Do not interpret `i` as an array subscript.

## Degradation direction

For one-dimensional problems, x2/x3 has only one cell, and is usually set to periodic. This avoids the introduction of physical boundaries in directions that do not participate in evolution. The same goes for x3 in two-dimensional problems.

## Discrete position of initial value

Hydro problem generator sets primitive/conserved in cell center. CT MHD The magnetic field must also be initialized on the face, and then the cell-centered B is calculated from the face value. If you add MHD by yourself, you cannot just set `mhd.b_cell`; the truly evolving independent magnetic field is `mhd.b_face`.

## What to ask when selecting a boundary

- Does the physical domain represent a periodic box?
- Will the wave or fluid hit the boundary during the simulation time?
- outflow Is reverse inflow possible?
- Which momentum/magnetic field component is required to change sign for a reflective boundary?
- Do boundaries inject/remove mass, momentum or energy into the domain?

Changes in conserved quantities must be explained in conjunction with boundary fluxes. The change in total momentum of Sod's outflow domain under pressure does not equal the failure of the conservation algorithm.

For the special steps, see [Changing Boundary Conditions](change-boundary-conditions).
