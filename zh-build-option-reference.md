[English](build-option-reference) | **中文**

# 构建选项参考

PANGU 要求 CMake 3.20、C++20 和独立构建目录。

## 物理装配

| 选项 | 值 | 含义 |
|---|---|---|
| `PHYSICS` | `sr`, `gr` | 狭义或广义相对论流体装配 |
| `METRIC` | `cks`, `mks`, `z4c` | GR 度规；SR 不设置 |
| `MODE` | `dynamic`, `static`, `sync` | 按需度规、静态存储或 Z4c 同步演化 |
| `ESTIMATOR` | `light`, `wave` | 时间步估计器注册项 |

推荐组合：

| 用途 | 配置 |
|---|---|
| SRHD/SRMHD | `PHYSICS=sr`, `ESTIMATOR=light` 或 `wave` |
| CKS 固定背景 GRMHD | `PHYSICS=gr`, `METRIC=cks`, `MODE=dynamic` |
| MKS 固定背景 GRMHD | `PHYSICS=gr`, `METRIC=mks`, `MODE=static`, `ESTIMATOR=wave` |
| 动态时空 | `PHYSICS=gr`, `METRIC=z4c`, `MODE=sync` |

Radiation 不再有 `-DRADIATION` CMake 选项；两个辐射后端始终编译，通过输入中的 `<plugins>` 启用。

## Backend 与功能

| 选项 | 默认 | 作用 |
|---|---:|---|
| `PANGU_ENABLE_MPI` | `ON` | OpenMPI 并行 |
| `PANGU_ENABLE_HDF5` | `ON` | Parallel HDF5 输出和 restart |
| `PANGU_ENABLE_OPENMP` | `OFF` | Kokkos OpenMP backend |
| `PANGU_ENABLE_CUDA` | `OFF` | Kokkos CUDA backend |
| `PANGU_SINGLE_PRECISION` | `OFF` | Parthenon `Real` 使用单精度 |
| `PANGU_ENABLE_TESTING` | `ON` | 注册 PANGU CTest |
| `BUILD_TESTING` | `ON` | CTest 总开关 |
| `PANGU_ENABLE_TWOPUNCTURES` | `OFF` | Z4c/SYNC TwoPuncturesC 初值 |
| `PANGU_PLUGIN_PATHS` | 空 | 分号分隔的外部插件路径 |

## `PARTHENON_ENABLE_HOST_COMM_BUFFERS`

多 GPU 构建必须设为 `ON`。GPU 数据先 staging 到 host buffer，再交给 MPI/UCX，规避 MPI 实现、CUDA IPC 和设备指针识别差异。代价是增加 device↔host 复制，因此单 GPU 不应仅为“可能更快”而开启。改变此选项后使用新构建目录。

## 安装

```

bash
cmake --install build-cpu --prefix /desired/prefix
```

安装内容包括 `bin/pangu`、`share/pangu/input/` 和公开 Plugin API 头文件。
