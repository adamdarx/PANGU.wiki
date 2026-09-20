**English** | [中文](zh-gpu-execution)

# GPU execution

The calculation kernel of PANGU is written through Kokkos, and the official Hydro/MHD representative path has been run on the NVIDIA GPU. GPU builds rely more on compiler, CUDA toolkit, driver and architecture matching than Serial.

## Verified reference configuration

```sh
cmake -S . -B build-cuda \
  -DCMAKE_CXX_COMPILER=clang++-18 \
  -DPANGU_ENABLE_MPI=OFF \
  -DPANGU_ENABLE_HDF5=OFF \
  -DPANGU_ENABLE_CUDA=ON \
  -DKokkos_ARCH_AMPERE86=ON
cmake --build build-cuda -j2
```

This configuration corresponds to Clang 18, CUDA 12.0 and compute capability 8.6. If your GPU is different, replace `Kokkos_ARCH_AMPERE86`. Don't keep the wrong architecture just to "make it compile".

## Compiler selection

The C++20 configuration shipped with Kokkos requires nvcc 12.2 or higher when using nvcc directly. The verified path for CUDA 12.0 uses Clang 18 as the CUDA frontend. Updating the tool chain may change the requirements and the current Kokkos/CMake report should prevail.

## Minimal run

```sh
mkdir -p run-cuda-sod
cd run-cuda-sod
../build-cuda/src/pangu -i ../input/hydro/sod.in \
  parthenon/mesh/nx1=32 \
  parthenon/meshblock/nx1=32 \
  parthenon/time/tlim=0.005
```

Successful compilation does not prove that the GPU is actually used. The runtime should be able to access NVIDIA drivers and devices; `cudaErrorInsufficientDriver` in the container/sandbox often indicates device isolation or driver mismatch.

## Performance Notes

Minimal issues are dominated by startup overhead and are not suitable for judging GPU performance. Gradually increase the grid and workload per block, and note the GPU model, architecture, block layout, output frequency, and compilation type. Compare CPU/GPU correctness first, then do performance measurements.

## MPI+GPU

Multi-GPU requires MPI, rank-to-device mapping and site binding rules. The PANGU build options allow combinations, but how they are launched is determined by the machine. Complete single GPU first, then expand to multiple ranks; don't assume that a rank will automatically bind a unique device.

For the complete command, see [Build and Run GPU](build-and-run-on-gpu).
