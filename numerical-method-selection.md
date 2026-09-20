**English** | [中文](zh-numerical-method-selection)

# Numerical method selection

The numerical method is determined by a combination of reconstruction, Riemann solver, time integrator, CFL and stability correction. Start with robust combinations in canonical inputs, then evaluate higher-order solutions using resolution sweeps, conservation, and constraint checks. Input values ​​are kept in lowercase, and algorithm names are written in the document as DC, PLM, PPM, PPMC, WENO-Z, LLF, HLLE, HLLC, HLLD.

## Reconstruction method

| Algorithms | Configuration values | Features | Recommended uses |
|---|---|---|---|
| DC | `dc` | First order, maximum dissipation | Debugging strong discontinuities and establishing baselines |
| PLM | `plm` | Restricted linear, second order | Universal starting point |
| PPM | `ppm` | Wider template, low dissipation | Smooth structure and high-resolution calculations |
| PPMC | `ppmc` | Standalone PPM variant | Requires Newtonian corresponding discrete form Hydro or SRHD |
| WENO-Z | `wenoz` | Nonlinear high-order weights | Problems involving both smooth areas and complex discontinuities |

PPM and PPMC are not aliases; `ppm4` is just a compatible configuration value of PPM. High-order methods require sufficient ghost zones and must pass convergence tests on the target problem.

## Riemann solver

- LLF is the most dissipative and has a simple path, suitable for debugging and FOFC rollback.
- HLLE uses only outside wave velocities and is suitable as a robust starting point for various physical systems.
- HLLC restores Hydro contact waves, only for non-isothermal Newtonian Hydro.
- Roe uses eigendecomposition, suitable for Newtonian Hydro, and falls back around invalid candidate states.
- HLLD restores more MHD wave structures, suitable for Newtonian MHD.

Relativistic Hydro and MHD use LLF or HLLE. See [Numerical Methods Reference](numerical-method-reference) for the complete applicable matrix.

## FOFC, floor and CFL

`fofc=true` checks higher-order candidate updates; if the predicted density or pressure is invalid, the adjacent faces are replaced with DC and LLF fluxes. Density and pressure floor ensure that the recovery state is available. When they fire frequently, you should check the initial value, bounds, resolution, and CFL instead of continuing to raise the floor to mask the problem.

It is recommended to start with `plm + hlle + rk2`. After confirming conservation, constraints, and resolution convergence, switch to PPM, WENO-Z, HLLC, or HLLD. Switching builds to `ESTIMATOR` will also change the time step sequence, this option must be logged when comparing results.
