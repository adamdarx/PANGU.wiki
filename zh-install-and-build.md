[English](install-and-build) | **中文**

# 安装与构建

本页使用 PANGU 推荐并已验证的 OpenMPI 5.0.10、Parallel HDF5 1.14.3 和 `-j4` 编译流程。所有命令默认从仓库根目录执行。

## 1. 检测或安装依赖

```

bash
./scripts/shell/setup_dependencies.sh
```

程序先从环境变量与 `PATH` 检测 CUDA、OpenMPI 和 Parallel HDF5，再让用户选择安装缺失项。只检查而不安装：

```

bash
./scripts/shell/setup_dependencies.sh --check
```

默认安装完成后加载环境：

```

bash
source "${HOME}/.local/pangu-deps/pangu-env.sh"
```

独立确认 HDF5 确实支持 MPI I/O：

```

bash
"${PANGU_OPENMPI_ROOT}/bin/mpirun" --version
"${PANGU_HDF5_ROOT}/bin/h5pcc" -showconfig | \
  grep -E 'HDF5 Version:|C Compiler:|Parallel HDF5:|Parallel Filtered Dataset Writes:'
"${PANGU_HDF5_ROOT}/bin/h5pcc" -show
```

必须看到 `Parallel HDF5: yes`，且 `h5pcc` 使用同一 OpenMPI 的 `mpicc`。MPI 可执行文件与 HDF5 内嵌 MPI 不一致时，即使链接成功也可能在并行输出时崩溃。

## 2. 获取完整源码

```

bash
git clone --recurse-submodules https://github.com/adamdarx/PANGU.git
cd PANGU
git submodule update --init --recursive
```

切换 PANGU commit 后再次运行 submodule 命令，使 Parthenon 与主仓库记录的 commit 一致。

## 3. 配置 CPU 版本

```

bash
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

PANGU 禁止源码内构建。更换编译器、MPI、CUDA backend 或 GPU 架构时必须使用新构建目录，不能复用旧 CMake cache。

## 4. 为什么 `ESTIMATOR` 是编译期选项

`ESTIMATOR` 从唯一注册表选择时间步估计模型：

- `light`：$\Delta t=\min_d(\Delta x_d/c_d)$；GR 中使用坐标光速，保守且不依赖流体状态。
- `wave`：$\Delta t=[\sum_d c_d/\Delta x_d]^{-1}$；使用流体特征速度，并可复用 Riemann face signal speed。

两者需要的数据和聚合运算不同。编译期选择使 Kokkos kernel 只实例化一种路径，避免 device 端字符串判断或虚函数，也让 MKS 等装配可以要求经过验证的 `wave` 组合。选项名是 `ESTIMATOR`，不是 `ESTIMATOR_MODE`。

## 5. 编译、检查与测试

```

bash
cmake --build build-cpu -j4
build-cpu/src/pangu --pangu-version
build-cpu/src/pangu --list-plugins
build-cpu/src/pangu --check-input -i input/hydro/hydro_advection.in
ctest --test-dir build-cpu --output-on-failure -j4
```

按名称或标签缩小测试范围：

```

bash
ctest --test-dir build-cpu -N
ctest --test-dir build-cpu -R 'pangu\.plugin\.registry' --output-on-failure
ctest --test-dir build-cpu -L plugin --output-on-failure -j4
```

测试集合随 PHYSICS、METRIC、MODE、backend 和可选库变化。生产计算应在实际使用的装配上运行对应测试。

下一步：[运行第一次模拟](zh-run-your-first-simulation)。GPU 和多卡构建见[GPU 构建与运行](zh-build-and-run-on-gpu)。
