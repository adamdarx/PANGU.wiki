[English](gpu-execution) | **中文**

# GPU 执行

PANGU 的计算 kernel 通过 Kokkos 编写，正式 Hydro/MHD 代表路径已在 NVIDIA GPU 上运行。GPU 构建比 Serial 更依赖编译器、CUDA toolkit、驱动和架构匹配。

## 已验证参考配置

```

sh
cmake -S . -B build-cuda \
  -DCMAKE_CXX_COMPILER=clang++-18 \
  -DPANGU_ENABLE_MPI=OFF \
  -DPANGU_ENABLE_HDF5=OFF \
  -DPANGU_ENABLE_CUDA=ON \
  -DKokkos_ARCH_AMPERE86=ON
cmake --build build-cuda -j2
```

该配置对应 Clang 18、CUDA 12.0 和 compute capability 8.6。你的 GPU 若不同，替换 `Kokkos_ARCH_AMPERE86`。不要为了“能编译”保留错误架构。

## 编译器选择

随附 Kokkos 的 C++20 配置在直接使用 nvcc 时要求 nvcc 12.2 或更高。CUDA 12.0 的已验证路径使用 Clang 18 作为 CUDA frontend。更新工具链可能改变要求，应以当前 Kokkos/CMake 报告为准。

## 最小运行

```

sh
mkdir -p run-cuda-sod
cd run-cuda-sod
../build-cuda/src/pangu -i ../input/hydro/sod.in \
  parthenon/mesh/nx1=32 \
  parthenon/meshblock/nx1=32 \
  parthenon/time/tlim=0.005
```

编译成功并不证明 GPU 被实际使用。运行时应能访问 NVIDIA 驱动和设备；容器/沙箱中的 `cudaErrorInsufficientDriver` 常表示设备隔离或驱动不匹配。

## 性能注意

极小问题会被启动开销主导，不适合判断 GPU 性能。逐步增加网格与每块工作量，并记录 GPU 型号、架构、块布局、输出频率和编译类型。先比较 CPU/GPU 正确性，再做性能测量。

## MPI+GPU

多 GPU 需要 MPI、rank-to-device 映射和站点绑定规则。PANGU 构建选项允许组合，但具体启动方式由机器决定。先完成单 GPU，再扩展多 rank；不要假设 rank 会自动绑定唯一设备。

完整命令见[构建并运行 GPU](zh-build-and-run-on-gpu)。
