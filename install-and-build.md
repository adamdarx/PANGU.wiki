**English** | [中文](zh-install-and-build)

# Install and build

This page uses the PANGU recommended and verified OpenMPI 5.0.10, Parallel HDF5 1.14.3 and `-j4` compilation processes. All commands are executed from the repository root directory by default.

## 1. Detect or install dependencies

```bash
./scripts/shell/setup_dependencies.sh
```

The program first detects CUDA, OpenMPI and Parallel HDF5 from environment variables and `PATH`, and then allows the user to choose to install the missing items. Just check without installing:

```bash
./scripts/shell/setup_dependencies.sh --check
```

Load the environment after the default installation is complete:

```bash
source "${HOME}/.local/pangu-deps/pangu-env.sh"
```

Independent confirmation that HDF5 does support MPI I/O:

```bash
"${PANGU_OPENMPI_ROOT}/bin/mpirun" --version
"${PANGU_HDF5_ROOT}/bin/h5pcc" -showconfig | \
  grep -E 'HDF5 Version:|C Compiler:|Parallel HDF5:|Parallel Filtered Dataset Writes:'
"${PANGU_HDF5_ROOT}/bin/h5pcc" -show
```


`Parallel HDF5: yes` must be seen, and `h5pcc` uses `mpicc` of the same OpenMPI. When the MPI executable is inconsistent with the HDF5 embedded MPI, it may crash on parallel output even if the link is successful.

## 2. Get the complete source code

```bash
git clone --recurse-submodules https://github.com/adamdarx/PANGU.git
cd PANGU
git submodule update --init --recursive
```

After switching the PANGU commit, run the submodule command again to make Parthenon consistent with the commit recorded in the main repository.

## 3. Configure CPU version

```bash
cmake -S . -B build-cpu \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER="${PANGU_OPENMPI_ROOT}/bin/mpicxx" \
  -DCMAKE_PREFIX_PATH="${PANGU_OPENMPI_ROOT};${PANGU_HDF5_ROOT}" \
  -DHDF5_ROOT="${PANGU_HDF5_ROOT}" \
  -DPHYSICS=sr \
  -DESTIMATOR=light \
  -DPANGU_ENABLE_MPI=ON \
  -DPANGU_ENABLE_HDF5=ON \
  -DPANGU_ENABLE_OPENMP=OFF \
  -DPANGU_ENABLE_CUDA=OFF \
  -DPANGU_ENABLE_TESTING=ON \
  -DBUILD_TESTING=ON
```

PANGU prohibits in-source building. When changing the compiler, MPI, CUDA backend or GPU architecture, you must use the new build directory, and the old CMake cache cannot be reused.

## 4. Why `ESTIMATOR` is a compile-time option

`ESTIMATOR` selects a time-step estimation model from a unique registry:

- `light`: $\Delta t=\min_d(\Delta x_d/c_d)$; coordinate light speed is used in GR, which is conservative and does not depend on the fluid state.
- `wave`: $\Delta t=[\sum_d c_d/\Delta x_d]^{-1}$; use fluid characteristic speed and can reuse Riemann face signal speed.

The two require different data and aggregation operations. The compile-time choice makes the Kokkos kernel only instantiate one path, avoiding device-side string judgment or virtual functions, and also allowing assemblies such as MKS to require the verified `wave` combination. The option name is `ESTIMATOR`, not `ESTIMATOR_MODE`.

## 5. Compile, check and test

```bash
cmake --build build-cpu -j4
build-cpu/src/pangu --pangu-version
build-cpu/src/pangu --list-plugins
build-cpu/src/pangu --check-input -i input/hydro/hydro_advection.in
ctest --test-dir build-cpu --output-on-failure -j4
```

Narrow your tests by name or label:

```bash
ctest --test-dir build-cpu -N
ctest --test-dir build-cpu -R 'pangu\.plugin\.registry' --output-on-failure
ctest --test-dir build-cpu -L plugin --output-on-failure -j4
```

Test collections vary with PHYSICS, METRIC, MODE, backend and optional libraries. Production calculations should run corresponding tests on the actual assembly used.

Next step: [Run first simulation](run-your-first-simulation). GPU and multi-GPU builds see [GPU Build and Run](build-and-run-on-gpu).
