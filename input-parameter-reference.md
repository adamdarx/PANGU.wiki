**English** | [中文](zh-input-parameter-reference)

# Input-parameter reference

Common PANGU-owned parameters are summarized here; source `GetOrAdd*` calls define authoritative types and defaults.

| Block/key | Default | Meaning |
|---|---:|---|
| `pangu/strict_parameters` | `true` | Reject unknown PANGU blocks and keys |
| `pangu/compatibility_mode` | `translate` | `translate` or `native` |
| `hydro/eos` | `ideal` | `ideal`, `adiabatic`, `isothermal` |
| `hydro/reconstruct` | `plm` | `dc`, `plm`, `ppm`, `ppm4`, `ppmc`, `wenoz` |
| `hydro/rsolver` | `hllc` | `llf`, `hlle`, `hllc`, `roe` |
| `hydro/gamma` | 1.4 | Greater than one |
| `hydro/cfl` | 0.4 | In $(0,1]$ |
| `mhd/eos` | `ideal` | Ideal/adiabatic/isothermal |
| `mhd/reconstruct` | `plm` | Registry-supported method |
| `mhd/rsolver` | `hlle` | `llf`, `hlle`, `hlld` |
| `mhd/gamma` | 5/3 | Greater than one |
| `mhd/cfl` | 0.3 | In $(0,1]$ |

Both fluid blocks provide positive density/pressure floors, nonnegative `nscalars`, `fofc`, and AMR refine/derefine tolerances. Core Parthenon keys define `problem_id`, Mesh sizes and bounds, six boundaries, `nghost`, refinement and levels, MeshBlock sizes, integrator, time/cycle limits, and output type/cadence/variables.

Select plugins through `<plugins>/enabled`. Diffusion, Ohmic, and viscosity use `<plugin/name>`; electron and radiation retain `<electrons>` and `<radiation>` for stable input/restart names. See the [plugin pages](plugins).
