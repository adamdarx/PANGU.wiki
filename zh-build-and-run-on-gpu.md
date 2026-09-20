[English](build-and-run-on-gpu) | **中文**

# 构建并运行 GPU 版本

## 单 GPU 与多 GPU 共用构建

先加载 README 推荐的 CUDA、OpenMPI 与 Parallel HDF5 环境，然后选择目标 Kokkos 架构。以下示例针对 compute capability 8.6：

```

bash
cmake -S . -B build-cuda \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER="$PWD/parthenon/external/Kokkos/bin/nvcc_wrapper" \
  -DCMAKE_PREFIX_PATH="${PANGU_OPENMPI_ROOT};${PANGU_HDF5_ROOT}" \
  -DHDF5_ROOT="${PANGU_HDF5_ROOT}" \
  -DPHYSICS=sr \
  -DESTIMATOR=light \
  -DPANGU_ENABLE_MPI=ON \
  -DPANGU_ENABLE_HDF5=ON \
  -DPANGU_ENABLE_CUDA=ON \
  -DPANGU_ENABLE_OPENMP=OFF \
  -DPARTHENON_ENABLE_HOST_COMM_BUFFERS=ON \
  -DKokkos_ARCH_AMPERE86=ON \
  -DPANGU_ENABLE_TESTING=ON \
  -DBUILD_TESTING=ON

cmake --build build-cuda -j4
ctest --test-dir build-cuda --output-on-failure -j4
```

必须把 `Kokkos_ARCH_AMPERE86` 换成目标 GPU 的实际架构。

## 为什么多 GPU 必须使用 host buffers

当前受支持路径明确要求 `PARTHENON_ENABLE_HOST_COMM_BUFFERS=ON`。每个 rank 的边界数据从 device view 复制到 host communication buffer，MPI/UCX 完成传输后再复制回 device。这条路径牺牲一部分通信性能，换取 OpenMPI、UCX、CUDA IPC 和不同集群拓扑下的一致行为。关闭它意味着把 device pointer 直接交给 MPI；除非整个 MPI 栈的 CUDA-aware 能力已经单独验证，否则可能在通信开始后崩溃。

## Slurm 四卡模板

```

bash
#!/usr/bin/env bash
#SBATCH --job-name=pangu-gpu4
#SBATCH --output=pangu-gpu4.%j.out
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=4
#SBATCH --gres=gpu:4
#SBATCH --partition=GPU80G
#SBATCH --qos=low

set -euo pipefail
module load gcc/12.2.0
module load cuda/12.6.0
source "${HOME}/.local/pangu-deps/pangu-env.sh"

mpirun -np "${SLURM_NTASKS}" \
  --mca pml ucx \
  --mca btl '^openib' \
  --mca coll '^hcoll' \
  ./build-cuda/src/pangu \
  -i input/performance/magnetised_bondi_mks_3072_gpu4.in
```

原则是一张 GPU 对应一个 MPI rank。提交前用 `--check-input`，运行后确认 rank 数、GPU 数、最终 cycle、有限值和输出完整性；“编译成功”不能替代真实 GPU 运行验证。
