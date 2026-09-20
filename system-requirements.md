**English** | [中文](zh-system-requirements)

# System requirements

## Recommended and verified dependency stack

| Components | Recommended Configuration | Check Commands |
|---|---|---|
| CMake | 3.20 or newer | `cmake --version` |
| C++ | GCC/Clang with C++20 support | `c++ --version` |
| OpenMPI | 5.0.10, CUDA-aware | `mpirun --version` |
| Parallel HDF5 | 1.14.3 | `h5pcc -showconfig` |
| Python | Python 3, required for testing | `python3 --version` |
| CUDA | 12.8.1 Recommended | `nvcc --version` |

Parthenon and Kokkos are fixed by Git submodule, and there is no need to download additional copies of unknown versions.

## MPI and HDF5 must match

Parallel HDF5 must be built from `mpicc` which is used by OpenMPI. confirm:

```bash
"${PANGU_HDF5_ROOT}/bin/h5pcc" -showconfig | +  grep -E 'HDF5 Version:|C Compiler:|Parallel HDF5:'
"${PANGU_HDF5_ROOT}/bin/h5pcc" -show
```


`Parallel HDF5: yes` must be present. If the MPI+HDF5 build only finds Serial HDF5, CMake will reject the configuration. The minimum HDF5 version when enabling parallel compression is 1.10.7.

## Backend

- Both backend switches are turned off: Kokkos Serial;
- `PANGU_ENABLE_OPENMP=ON`: OpenMP CPU;
- `PANGU_ENABLE_CUDA=ON`: NVIDIA GPU, the correct `Kokkos_ARCH_*` must be specified;
- Multi-GPU: additional requirement `PARTHENON_ENABLE_HOST_COMM_BUFFERS=ON`.

## Store layout

Disable in-source builds. Each toolchain uses a separate directory:

```text
build-cpu/
build-cuda/
build-z4c/
run/
```

Create a new directory after changing the compiler, MPI, HDF5, CUDA or Kokkos architecture. Do not try to patch the old cache.
