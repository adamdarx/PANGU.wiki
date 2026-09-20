**English** | [中文](zh-checking-conservation)

# Checking conservation

Finite-volume fluxes cancel on internal faces, but domain totals also depend on physical boundaries and source terms. For a source-free periodic box, mass, momentum, and total energy should drift only by floating-point and discrete-correction errors:

```text
relative drift = |Q(t)-Q(0)| / max(|Q(0)|, Q_scale)
```

Use an absolute scale when the initial value is near zero. Outflow boundaries carry flux away; reflecting walls can change domain momentum through pressure. Acceleration, cooling, heating, and dissipation must be included in the budget.

For AMR, volume-weight active cells without double-counting covered coarse cells. MHD checks also include magnetic energy, `mhd_max_abs_divb`, net face magnetic flux, and continuity across AMR and restart. Report initial/final values, maximum drift, boundaries, sources, FOFC/floor activity, grid, and time span.
