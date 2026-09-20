[English](relativity) | **中文**

# 相对论流体与时空演化

PANGU 在核心源码中提供狭义相对论流体（SRHD）、狭义相对论磁流体（SRMHD）、固定背景广义相对论流体（GRHD）和固定背景广义相对论磁流体（GRMHD）。Z4c 模块还可以演化动态时空，并通过同步模式与 GRHD 或 GRMHD 耦合。辐射和电子加热由插件提供。

## 构建时确定几何

相对论物理与几何组合在配置阶段确定：

```

bash
cmake -S . -B build-gr \
  -DPHYSICS=gr \
  -DMETRIC=mks \
  -DMODE=static
cmake --build build-gr -j4
```

`PHYSICS` 选择 Newtonian、SR 或 GR 方程；`METRIC` 选择 Minkowski、CKS、MKS 或 Z4c；`MODE` 选择静态背景、动态背景或同步演化。输入文件中的 `<geometry>/expected_metric` 可防止把针对某种几何的输入交给不兼容的二进制文件。完整组合以 CMake 配置阶段的报错和[构建选项参考](zh-build-option-reference)为准。

## 守恒量与恢复

相对论有限体积更新写成

$$
\partial_t\left(\sqrt{\gamma}\,\mathbf U\right)
+\partial_i\left(\sqrt{\gamma}\,\mathbf F^i\right)
=\sqrt{\gamma}\,\mathbf S,
$$

其中 $\gamma$ 是空间度规行列式。通量更新得到守恒量后，程序必须求解非线性关系以恢复密度、压力和四速度。恢复过程中的 floor、Lorentz 因子上限和磁化限制属于数值安全边界；它们频繁触发通常意味着初值、分辨率、边界或 CFL 需要调整。

SRHD 与 SRMHD 使用 Minkowski 几何；固定背景 GRHD/GRMHD 可使用 CKS 或 MKS。相对论 Hydro 和 MHD 均支持 LLF、HLLE；重构方法的具体适用范围见[数值方法参考](zh-numerical-method-reference)。

## Z4c 与同步物质

`METRIC=z4c`、`MODE=sync` 构建会演化 Z4c 变量，并在每个阶段完成 ADM 量重建、物质应力能张量计算和几何—物质同步。该构建只接受 `nr_*` 或 `sync_*` 问题，避免把固定背景输入误用于动态时空。

对应输入集中在：

- `input/relativity/`：SR、固定背景 GR、Bondi 和环面问题；
- `input/numerical_relativity/`：Minkowski、规范波、Schwarzschild、TOV、双黑洞初值及同步 GRHD/GRMHD 问题。

## 运行前检查

先用 `pangu --check-input <input>` 检查编译配置和输入是否一致，再运行较低分辨率的短算例。除密度、压力和 Lorentz 因子外，GRMHD 还应监控磁化与 $\nabla\cdot\mathbf B$；Z4c 计算应同时检查 Hamiltonian、动量约束和边界反射。生产计算应保留二进制版本、完整输入、CMakeCache 和 restart 验证结果。
