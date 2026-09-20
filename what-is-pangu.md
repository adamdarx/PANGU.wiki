**English** | [中文](zh-what-is-pangu)

# Meet PANGU

PANGU is a set of C++20 programs for numerical simulations of astrophysical fluids and magnetofluids. It uses finite volume methods to advance conservation equations and has access to basic capabilities such as Serial, MPI, GPU, grid tiling, AMR, output and restart through Kokkos/Parthenon.

## What is it suitable for?

The current version covers Newtonian, SR, fixed background GR and Z4c/SYNC physics assemblies. The repository comes with the following entry representative problems:

- Sod shock tube, linear sound wave, fluid advection, explosion wave;
- Kelvin–Helmholtz and Rayleigh–Taylor instabilities;
- Brio–Wu MHD shock tube, circularly polarized Alfvén waves;
- Magnetic loop advection and Orszag–Tang vortices.

These inputs serve as both a runnable example and a starting point for understanding the parameters and validating the native environment. PANGU is not a graphical application: the user describes the computational domain, physical model, numerical algorithm and output through text input files, the program is run on the command line, and the results are analyzed using history, CSV or HDF5 data.

## Relationship between PANGU and other frameworks

```text
AthenaK ── physics algorithms and discretization ──► PANGU
                                      │
AthenaPK ── Parthenon application design reference ──┤
KHARMA  ── GRMHD and geometry design reference ──────┤
                                      ▼
Parthenon ── Mesh, MPI, AMR, output, restart, Kokkos
```

The goal of PANGU is to completely rewrite the functionality of AthenaK without duplicating AthenaK's own mesh and communication infrastructure. The physical algorithm is implemented in `src/` of PANGU, and the framework life cycle is handed over to Parthenon. AthenaPK and KHARMA provide design and cross-validation reference and do not limit the final functional scope of PANGU.

## What does a simulation include?

A typical run consists of four parts:

1. Select the input file `problem_id` and define the mesh, boundaries, stopping conditions and physical parameters.
2. PANGU registers the corresponding Hydro or MHD package and problem generator for the selected problem.
3. Parthenon establishes Mesh/MeshBlock, and PANGU driver calculates flux, updates status, exchanges boundaries and estimates the next time step according to the Runge–Kutta stage.
4. Parthenon writes out history, HDF5 or restart according to the output block in the input. The problem callback can also write out a small CSV.

Ordinary users only need to master input, operation and analysis; internal concepts such as packages and task charts are advanced content for developers.

## Current boundary

Relativity, Z4c and six official plug-ins have entered the current source code. Different capabilities rely on specific compilation assembly, plug-ins and test matrices; please consult [Capabilities and Limitations](capability-and-limitations) before running, and check the executable using `--pangu-version`, `--list-plugins` and `--check-input`.

Next step: [Check system requirements](system-requirements).
