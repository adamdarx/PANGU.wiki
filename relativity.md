**English** | [中文](zh-relativity)

# Relativistic fluids and spacetime evolution

PANGU core provides SRHD, SRMHD, fixed-background GRHD, and fixed-background GRMHD. Z4c can evolve a dynamical spacetime and couple it to GRHD or GRMHD in synchronized mode. Radiation and electron heating are plugins.

## Build-time geometry

```bash
cmake -S . -B build-gr \
  -DPHYSICS=gr \
  -DMETRIC=mks \
  -DMODE=static
cmake --build build-gr -j4
```

`PHYSICS` selects Newtonian, SR, or GR equations; `METRIC` selects Minkowski, CKS, MKS, or Z4c; and `MODE` selects static, dynamic, or synchronized evolution. `<geometry>/expected_metric` prevents an input from being used with an incompatible executable. See the [build-option reference](build-option-reference).

The relativistic finite-volume system has the form

$$
\partial_t\left(\sqrt{\gamma}\,\mathbf U\right)
+\partial_i\left(\sqrt{\gamma}\,\mathbf F^i\right)
=\sqrt{\gamma}\,\mathbf S.
$$

After a conserved update, nonlinear primitive recovery determines density, pressure, and four-velocity. Floors, Lorentz-factor limits, and magnetization limits are numerical safety bounds; frequent activation points to problems in initial data, resolution, boundaries, or CFL.

SRHD/SRMHD use Minkowski geometry, while fixed-background GRHD/GRMHD can use CKS or MKS. Relativistic Hydro and MHD support LLF and HLLE.

## Z4c and synchronized matter

A `METRIC=z4c`, `MODE=sync` build evolves Z4c fields and reconstructs ADM quantities, computes matter stress-energy, and synchronizes geometry and matter at each stage. It accepts only `nr_*` or `sync_*` problems.

- `input/relativity/`: SR, fixed-background GR, Bondi, and torus problems.
- `input/numerical_relativity/`: Minkowski, gauge-wave, Schwarzschild, TOV, puncture, and synchronized GRHD/GRMHD problems.

Use `pangu --check-input <input>` before a short low-resolution run. Monitor positivity, Lorentz factor, magnetization, and $\nabla\cdot\mathbf B$; for Z4c also monitor Hamiltonian and momentum constraints and boundary reflections.
