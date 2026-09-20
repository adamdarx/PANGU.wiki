**English** | [中文](zh-Home)

# PANGU Wiki

PANGU is a C++20 astrophysical simulation framework built on Parthenon and Kokkos. It covers Newtonian HD/MHD, SRHD/SRMHD, fixed-background GRHD/GRMHD, Z4c dynamical-spacetime coupling, and optional physics plugins with versioned dependency management.

## Where to start

| Goal | Reading path |
|---|---|
| First build | [System requirements](system-requirements) → [Installation and build](install-and-build) → [First simulation](run-your-first-simulation) |
| Production input | [Input anatomy](input-file-anatomy) → [Choose a problem](choosing-a-physics-problem) → [Numerical methods](numerical-method-selection) |
| Optional physics | [Plugin overview](plugins) → the relevant official-plugin page |
| Algorithms | [Finite volume](finite-volume-method) → [Reconstruction](reconstruction) → [Riemann solvers](riemann-solvers) |
| GPU/MPI server | [Build and run on GPUs](build-and-run-on-gpu) |
| Extend PANGU | [Source-tree tour](source-tree-tour) → [Driver and task contracts](driver-and-task-contracts) |

## Main capabilities

- Newtonian ideal/isothermal HD and face-centered CT MHD;
- SRHD, SRMHD, and fixed-background CKS/MKS GRHD/GRMHD;
- synchronized Z4c and GRHD/GRMHD evolution;
- DC, PLM, PPM, PPMC, and WENO-Z reconstruction;
- LLF, HLLE, HLLC, HLLD, and Roe registered by physics system;
- MPI, AMR/SMR, Parallel HDF5, restart, OpenMP, and CUDA;
- Diffusion, Ohmic, viscosity, electron, Radiation Cooling, and Radiation Transport plugins.

```bash
build/src/pangu --pangu-version
build/src/pangu --list-plugins
build/src/pangu --check-input -i input/hydro/hydro_advection.in
ctest --test-dir build --output-on-failure -j4
```

Archive the Git commit, Parthenon commit, CMake configuration, input, plugin lock file, dependency versions, and complete launch command with production results. When documentation and a binary disagree, trust `--pangu-version`, `--list-plugins`, and the current source registries.
