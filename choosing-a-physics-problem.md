**English** | [中文](zh-choosing-a-physics-problem)

# Select physics problem

PANGU selects the problem generator and corresponding physical package through `<parthenon/job>/problem_id`. When choosing a problem, first judge the equation system, and then consider the dimensions, boundaries, and the phenomenon you want to verify.

## Stability issue list

| `problem_id` | Equations | Dimensions | Fit for purpose | Sample input |
|---|---|---:|---|---|
| `advection` | Scalar advection | 1–3D | Frame, AMR, error and restart | `input/tests/advection*.in` |
| `sod` | Hydro | 1D | Shock wave and contact discontinuity | `input/hydro/sod.in` |
| `hydro_advection` | Hydro | 1D | Isothermal advection, passive scalar | `input/hydro/hydro_advection.in` |
| `linear_wave` | Hydro | 1D | Smooth wave, convergence | `input/hydro/linear_wave.in` |
| `blast` | Hydro | 2D | Strong shock wave, AMR, HDF5/restart | `input/hydro/blast.in` |
| `kh` | Hydro | 2D | Kelvin–Helmholtz instability | `input/hydro/kh.in` |
| `rt` | Hydro | 2D | Rayleigh–Taylor and gravity source | `input/hydro/rt.in` |
| `brio_wu` | CT MHD | 1D | MHD shock wave | `input/mhd/brio_wu.in` |
| `cpaw` | CT MHD | 1D | Alfvén wave, convergence | `input/mhd/cpaw.in` |
| `field_loop` | CT MHD | 2D | Magnetic field loop, no divergence constraints | `input/mhd/field_loop.in` |
| `orszag_tang` | CT MHD | 2D | Nonlinear MHD Vortex | `input/mhd/orszag_tang.in` |

The registry also contains the internal name `mhd_shock`, regular users should use the officially entered `brio_wu`.

## How to make a choice

- First time use: `sod`. It is fast, the output is simple, and the physical structure is clear.
- Check smoothing issue accuracy: Hydro `linear_wave` or MHD `cpaw`.
- Test AMR/HDF5/restart: `blast`, but first understand its 2D cost and output dependencies.
- Check CT: `field_loop` or `orszag_tang`, and monitor `mhd_max_abs_divb` at the same time.
- Study isothermal flows or scalars: changed from `hydro_advection`.

## Don't just replace problem_id

Different problems require different `<problem>` parameters, meshes, boundaries and physics packages. Directly changing `problem_id` in the Sod input to `field_loop` will not automatically produce a reasonable two-dimensional MHD configuration. The safest method is to copy the canonical input closest to the target and modify it one by one.

## Theory of relativity and plug-in issues

`input/relativity/` provides SR, Bondi, torus and electron examples, `input/numerical_relativity/` provides Z4c/SYNC examples, and `input/radiation/` provides transport examples. They require matching PHYSICS/METRIC/MODE and `<plugins>`; do `--check-input` first, don't just replace the Newtonian input `problem_id`.

See [Problem Generator Reference](problem-generator-reference) for the complete registration name.
