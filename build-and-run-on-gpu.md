**English** | [中文](zh-build-and-run-on-gpu)

# Build and run on GPUs

Load the recommended CUDA, OpenMPI, and Parallel HDF5 environment, then select the actual Kokkos architecture. This example targets compute capability 8.6:

```bash
cmake -S . -B build-cuda \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER="$PWD/parthenon/external/Kokkos/bin/nvcc_wrapper" \
  -DCMAKE_PREFIX_PATH="${PANGU_OPENMPI_ROOT};${PANGU_HDF5_ROOT}" \
  -DHDF5_ROOT="${PANGU_HDF5_ROOT}" \
  -DPHYSICS=sr -DESTIMATOR=light \
  -DPANGU_ENABLE_MPI=ON -DPANGU_ENABLE_HDF5=ON \
  -DPANGU_ENABLE_CUDA=ON -DPANGU_ENABLE_OPENMP=OFF \
  -DPARTHENON_ENABLE_HOST_COMM_BUFFERS=ON \
  -DKokkos_ARCH_AMPERE86=ON \
  -DPANGU_ENABLE_TESTING=ON -DBUILD_TESTING=ON
cmake --build build-cuda -j4
ctest --test-dir build-cuda --output-on-failure -j4
```

Replace `Kokkos_ARCH_AMPERE86` with the target GPU. Multi-GPU builds must use `PARTHENON_ENABLE_HOST_COMM_BUFFERS=ON`: device boundary data is staged through host buffers for consistent OpenMPI/UCX behavior across CUDA IPC and cluster topologies.

Use one MPI rank per GPU. Before submission run `--check-input`; afterward verify rank/GPU counts, final cycle, finite values, and complete output. A successful build is not a multi-GPU runtime test.
