[English](Home) | **中文**

# PANGU Wiki

PANGU 是基于 Parthenon 与 Kokkos 的 C++20 天体物理模拟框架，覆盖 Newtonian HD/MHD、SRHD/SRMHD、固定背景 GRHD/GRMHD、Z4c 动态时空耦合，以及通过版本化依赖管理的可选物理插件。

## 从哪里开始

| 目标 | 阅读路径 |
|---|---|
| 第一次构建 | [系统要求](zh-system-requirements) → [安装与构建](zh-install-and-build) → [第一次模拟](zh-run-your-first-simulation) |
| 准备生产输入 | [输入文件结构](zh-input-file-anatomy) → [选择物理问题](zh-choosing-a-physics-problem) → [数值方法](zh-numerical-method-selection) |
| 使用可选物理 | [插件总览](zh-plugins) → 对应官方插件页 |
| 理解算法 | [有限体积](zh-finite-volume-method) → [Reconstruction](zh-reconstruction) → [Riemann Solver](zh-riemann-solvers) |
| GPU/MPI 服务器 | [GPU 构建与多卡运行](zh-build-and-run-on-gpu) |
| 扩展代码 | [源码树](zh-source-tree-tour) → [Driver 与任务合同](zh-driver-and-task-contracts) |

## 当前主要能力

- Newtonian ideal/isothermal HD 与面心 CT MHD；
- SRHD、SRMHD、CKS/MKS 固定背景 GRHD/GRMHD；
- Z4c 与 GRHD/GRMHD 同步演化；
- DC、PLM、PPM、PPMC、WENO-Z reconstruction；
- LLF、HLLE、HLLC、HLLD、Roe 等按物理系统注册的 Riemann solver；
- MPI、AMR/SMR、Parallel HDF5、restart、OpenMP 与 CUDA；
- diffusion、Ohmic、viscosity、electron、radiation cooling、radiation transport 六个官方插件。

## 快速验证

```

bash
build/src/pangu --pangu-version
build/src/pangu --list-plugins
build/src/pangu --check-input -i input/hydro/hydro_advection.in
ctest --test-dir build --output-on-failure -j4
```

生产结果应保存 Git commit、Parthenon commit、CMake 配置、输入、插件锁文件、依赖版本和完整运行命令。页面与实际二进制不一致时，以 `--pangu-version`、`--list-plugins` 和当前源码注册表为准。
