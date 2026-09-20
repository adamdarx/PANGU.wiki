**English** | [中文](zh-capability-and-limitations)

# Capabilities and limitations

| Feature | Status | Main limitation |
|---|---|---|
| Newtonian HD/MHD | Available | No self-gravity or reaction network |
| SRHD/SRMHD | Available | Requires `PHYSICS=sr` |
| CKS/MKS GRMHD | Available | Geometry is fixed at build time |
| Z4c/SYNC | Available | Requires `METRIC=z4c, MODE=sync`; TwoPuncturesC is optional |
| Diffusion | Plugin | Unsplit integration only; RKL2 is not connected |
| Ohmic | Plugin | Constant coefficient; requires MHD |
| Viscosity | Plugin | Constant-coefficient isotropic model |
| Electron | Plugin | Relativistic MHD; cannot yet be combined with cooling |
| Radiation cooling | Plugin | Target-thickness model for GRMHD |
| Radiation transport | Plugin | Minkowski Hydro only; angular fluxes are not implemented |

## Inspecting an executable

```bash
pangu --pangu-version
pangu --list-plugins
pangu --check-input -i case.in
```

These commands report the compiled physics assembly, compiled plugins, and whether an input is valid. Production simulations should also run the CTest cases carrying the applicable backend and physics labels.
