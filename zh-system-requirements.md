[English](system-requirements) | **中文**

# 系统要求

## 推荐并已验证的依赖栈

| 组件 | 推荐配置 | 检查命令 |
|---|---|---|
| CMake | 3.20 或更新 | `cmake --version` |
| C++ | 支持 C++20 的 GCC/Clang | `c++ --version` |
| OpenMPI | 5.0.10，CUDA-aware | `mpirun --version` |
| Parallel HDF5 | 1.14.3 | `h5pcc -showconfig` |
| Python | Python 3，测试需要 | `python3 --version` |
| CUDA | 12.8.1 推荐 | `nvcc --version` |

Parthenon 与 Kokkos 由 Git submodule 固定，不需要另行下载版本不明的副本。

## MPI 与 HDF5 必须匹配

Parallel HDF5 必须用 PANGU 所用 OpenMPI 的 `mpicc` 构建。确认：

```

bash
"${PANGU_HDF5_ROOT}/bin/h5pcc" -showconfig | +  grep -E 'HDF5 Version:|C Compiler:|Parallel HDF5:'
"${PANGU_HDF5_ROOT}/bin/h5pcc" -show
```

必须出现 `Parallel HDF5: yes`。MPI+HDF5 构建若只找到 Serial HDF5，CMake 会拒绝配置。启用并行压缩时最低 HDF5 版本为 1.10.7。

## Backend

- 两个 backend 开关都关闭：Kokkos Serial；
- `PANGU_ENABLE_OPENMP=ON`：OpenMP CPU；
- `PANGU_ENABLE_CUDA=ON`：NVIDIA GPU，必须指定正确的 `Kokkos_ARCH_*`；
- 多 GPU：额外要求 `PARTHENON_ENABLE_HOST_COMM_BUFFERS=ON`。

## 存储布局

禁止 in-source build。每套工具链使用独立目录：

```

text
build-cpu/
build-cuda/
build-z4c/
run/
```

更换编译器、MPI、HDF5、CUDA 或 Kokkos 架构后新建目录，不要试图修补旧 cache。
