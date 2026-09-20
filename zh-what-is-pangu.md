[English](what-is-pangu) | **中文**

# 认识 PANGU

PANGU 是一套用于天体物理流体和磁流体数值模拟的 C++20 程序。它使用有限体积方法推进守恒方程，并通过 Kokkos/Parthenon 获得 Serial、MPI、GPU、网格分块、AMR、输出和 restart 等基础能力。

## 它适合做什么

当前版本覆盖 Newtonian、SR、固定背景 GR 和 Z4c/SYNC 物理装配。仓库自带以下入门代表问题：

- Sod 激波管、线性声波、流体平流、爆炸波；
- Kelvin–Helmholtz 与 Rayleigh–Taylor 不稳定性；
- Brio–Wu MHD 激波管、圆偏振 Alfvén 波；
- 磁场环平流和 Orszag–Tang 涡旋。

这些输入既是可运行示例，也是理解参数和验证本机环境的起点。PANGU 不是图形化应用：用户通过文本输入文件描述计算域、物理模型、数值算法和输出，程序在命令行运行，再使用 history、CSV 或 HDF5 数据分析结果。

## PANGU 与其他框架的关系

```

text
AthenaK ──物理算法与离散公式──► PANGU
                                      │
AthenaPK ──Parthenon 应用组织参考─────┤
KHARMA  ──GRMHD/几何设计参考──────────┤
                                      ▼
Parthenon ──Mesh、MPI、AMR、输出、restart、Kokkos
```

PANGU 的目标是完整重写 AthenaK 的功能，但不复制 AthenaK 自己的 Mesh 和通信基础设施。物理算法在 PANGU 的 `src/` 中实现，框架生命周期交给 Parthenon。AthenaPK 和 KHARMA 提供设计与交叉验证参考，并不限定 PANGU 最终功能范围。

## 一次模拟包含什么

一次典型运行由四部分组成：

1. 输入文件选择 `problem_id`，定义网格、边界、停止条件和物理参数。
2. PANGU 根据问题注册对应的 Hydro 或 MHD package 与问题生成器。
3. Parthenon 建立 Mesh/MeshBlock，PANGU driver 按 Runge–Kutta stage 计算通量、更新状态、交换边界并估计下一时间步。
4. Parthenon 按输入中的输出块写出 history、HDF5 或 restart，问题回调可另外写出小型 CSV。

普通用户只需掌握输入、运行和分析；package、任务图等内部概念属于开发者进阶内容。

## 当前边界

相对论、Z4c 和六个官方插件已经进入当前源码。不同能力依赖特定编译装配、插件和测试矩阵；运行前请查阅[能力与限制](zh-capability-and-limitations)，并使用 `--pangu-version`、`--list-plugins` 与 `--check-input` 核对 executable。

下一步：[检查系统要求](zh-system-requirements)。
