[English](choosing-a-physics-problem) | **中文**

# 选择物理问题

PANGU 通过 `<parthenon/job>/problem_id` 选择问题生成器和对应物理 package。选择问题时先判断方程系统，再考虑维度、边界和想验证的现象。

## 稳定问题清单

| `problem_id` | 方程 | 维度 | 适合用途 | 样例输入 |
|---|---|---:|---|---|
| `advection` | 标量平流 | 1–3D | 框架、AMR、误差与 restart | `input/tests/advection*.in` |
| `sod` | Hydro | 1D | 激波与接触间断 | `input/hydro/sod.in` |
| `hydro_advection` | Hydro | 1D | 等温平流、被动标量 | `input/hydro/hydro_advection.in` |
| `linear_wave` | Hydro | 1D | 平滑波、收敛性 | `input/hydro/linear_wave.in` |
| `blast` | Hydro | 2D | 强激波、AMR、HDF5/restart | `input/hydro/blast.in` |
| `kh` | Hydro | 2D | Kelvin–Helmholtz 不稳定性 | `input/hydro/kh.in` |
| `rt` | Hydro | 2D | Rayleigh–Taylor 与重力源 | `input/hydro/rt.in` |
| `brio_wu` | CT MHD | 1D | MHD 激波 | `input/mhd/brio_wu.in` |
| `cpaw` | CT MHD | 1D | Alfvén 波、收敛性 | `input/mhd/cpaw.in` |
| `field_loop` | CT MHD | 2D | 磁场环、无散约束 | `input/mhd/field_loop.in` |
| `orszag_tang` | CT MHD | 2D | 非线性 MHD 涡旋 | `input/mhd/orszag_tang.in` |

注册表还包含内部名称 `mhd_shock`，普通用户应使用有正式输入的 `brio_wu`。

## 如何做选择

- 首次使用：`sod`。它快、输出简单、物理结构清楚。
- 检查平滑问题精度：Hydro `linear_wave` 或 MHD `cpaw`。
- 测试 AMR/HDF5/restart：`blast`，但先理解其二维成本和输出依赖。
- 检查 CT：`field_loop` 或 `orszag_tang`，并同时监控 `mhd_max_abs_divb`。
- 研究等温流或标量：从 `hydro_advection` 改起。

## 不要只替换 problem_id

不同问题需要不同的 `<problem>` 参数、网格、边界和物理 package。把 Sod 输入中的 `problem_id` 直接改成 `field_loop` 不会自动产生合理二维 MHD 配置。最安全的方法是复制最接近目标的正式输入，再逐项修改。

## 相对论与插件问题

`input/relativity/` 提供 SR、Bondi、torus 和 electron 示例，`input/numerical_relativity/` 提供 Z4c/SYNC 示例，`input/radiation/` 提供 transport 示例。它们要求匹配的 PHYSICS/METRIC/MODE 和 `<plugins>`；先执行 `--check-input`，不要只替换 Newtonian 输入的 `problem_id`。

完整注册名见[问题生成器参考](zh-problem-generator-reference)。
