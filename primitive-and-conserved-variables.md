**English** | [中文](zh-primitive-and-conserved-variables)

# Primitive and conserved variables

Physical interpretation uses density, velocity, pressure, and magnetic field, while conservative updates use density, momentum density, and total energy.

```text
W = [rho, v1, v2, v3, p]
U = [rho, rho v1, rho v2, rho v3, E]
E = p/(gamma-1) + 1/2 rho |v|^2
```

Isothermal Hydro does not evolve `E`; pressure follows from `rho c_s²`. Passive scalars are mass fractions in primitive form and `rho × fraction` in conserved form. Ideal MHD adds magnetic energy and evolves `mhd.b_face` independently; `mhd.b_cell` is derived.

Independent fields are advanced, exchanged, and restored from restart. Derived fields are recomputed for fluxes, diagnostics, or output. Thus `hydro.cons` is independent and `hydro.prim` derived; for MHD, `mhd.cons` and `mhd.b_face` are independent while primitive, cell B, and divB are derived.

Conserved-to-primitive recovery checks density, computes velocity from momentum, and obtains pressure after subtracting kinetic and, for MHD, magnetic energy. Floors keep the state finite and positive but alter conservation and physics when activated frequently; monitor them explicitly.
