**English** | [中文](zh-build-option-reference)

# Build-option reference

PANGU requires CMake 3.20, C++20, and an out-of-source build.

| Option | Values | Meaning |
|---|---|---|
| `PHYSICS` | `sr`, `gr` | Special- or general-relativistic fluid assembly |
| `METRIC` | `cks`, `mks`, `z4c` | GR metric; unset for SR |
| `MODE` | `dynamic`, `static`, `sync` | On-demand metric, stored static metric, or synchronized Z4c evolution |
| `ESTIMATOR` | `light`, `wave` | Timestep-estimator registry entry |

Recommended combinations include SR with `ESTIMATOR=light` or `wave`; CKS GR with `MODE=dynamic`; MKS GR with `MODE=static, ESTIMATOR=wave`; and dynamical spacetime with `METRIC=z4c, MODE=sync`.

There is no `-DRADIATION` option. Both radiation backends are compiled as plugins and enabled through `<plugins>` in the input.

| Option | Default | Purpose |
|---|---:|---|
| `PANGU_ENABLE_MPI` | `ON` | OpenMPI parallelism |
| `PANGU_ENABLE_HDF5` | `ON` | Parallel HDF5 output and restart |
| `PANGU_ENABLE_OPENMP` | `OFF` | Kokkos OpenMP backend |
| `PANGU_ENABLE_CUDA` | `OFF` | Kokkos CUDA backend |
| `PANGU_SINGLE_PRECISION` | `OFF` | Single-precision Parthenon `Real` |
| `PANGU_ENABLE_TESTING` | `ON` | Register PANGU CTest tests |
| `BUILD_TESTING` | `ON` | Master CTest switch |
| `PANGU_ENABLE_TWOPUNCTURES` | `OFF` | TwoPuncturesC initial data for Z4c/SYNC |
| `PANGU_PLUGIN_PATHS` | Empty | Semicolon-separated external-plugin paths |

## Host communication buffers

Multi-GPU builds must use `PARTHENON_ENABLE_HOST_COMM_BUFFERS=ON`. Device data is staged through host buffers before MPI/UCX transfer, avoiding variation in CUDA IPC and device-pointer support across MPI installations. This adds device–host copies; it is a compatibility requirement for the supported multi-GPU path, not a general single-GPU optimization. Use a fresh build directory after changing it.

```bash
cmake --install build-cpu --prefix /desired/prefix
```

Installation includes `bin/pangu`, `share/pangu/input/`, and public Plugin API headers.
