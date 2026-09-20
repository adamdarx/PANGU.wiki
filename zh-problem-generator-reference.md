[English](problem-generator-reference) | **中文**

# 问题生成器参考

## 稳定问题

| `problem_id` | Package | 关键 `<problem>` 参数（默认） | 输出/诊断 |
|---|---|---|---|
| `advection` | advection | 参数在 `<advection>` | `pangu-advection-errors.dat` |
| `hydro_advection` | Hydro | `ambient_density=1`,`ambient_pressure=1`,`amplitude=1e-4`,`velocity=1`,`x0=0` | final CSV、解析误差 |
| `sod` | Hydro | `x0=0`; left/right density 1/0.125, pressure 1/0.1, velocity 0/0 | final CSV |
| `linear_wave` | Hydro | ambient density/pressure 1，`amplitude=1e-4`,`x0=0` | final CSV、解析误差 |
| `blast` | Hydro | `radius=0.1`,`x0/y0/z0=0`,`ambient_density=1`,`ambient_pressure=1`,`inner_pressure=10` | final CSV |
| `kh` | Hydro | inner/outer density 2/1，shear 0.5/-0.5，`width=0.025`,`amplitude=1e-4`,`y0=0` | final CSV |
| `rt` | Hydro | inner/outer density 2/1，`interface=0`,`width=0.025`,`amplitude=1e-4` | final CSV |
| `mhd_shock`/`brio_wu` | MHD | left/right density, pressure；`b1=0.75`,`b2_left=1`,`b2_right=-1` | MHD final CSV |
| `cpaw` | MHD | `b_par=1`,`b_perp=0.1`,`v_perp=b_perp`,`v_par=0`,`pres=0.1`,`right_polar=true` | final CSV、divB |
| `field_loop` | MHD | `x0/y0=0`,`radius=0.3`,`amplitude=1e-3`,`vflow=1`,`pressure=1` | final CSV、divB |
| `orszag_tang` | MHD | 解析标准状态，无必需 `<problem>` key | final CSV、divB |

## 参数共用注意

`<problem>` schema 是多个生成器的合法 key 并集；某个 key 合法不代表当前 problem 会使用它。严格模式能发现未知拼写，但不能发现“合法却对当前问题无效”的语义错误。以正式输入和 pgen 源码为准。

## MPI 终态 CSV

单 rank 写 `pangu-hydro-final.csv` / `pangu-mhd-final.csv`；多 rank 的问题回调可能按 `rank%05d` 分文件。通用并行场分析应优先用 HDF5，而不是手工依赖 rank CSV。

## 其他问题

相对论、Z4c 和 radiation problem generator 的完整集合以 `pangu --check-input`、`input/relativity/`、`input/numerical_relativity/` 与 `input/radiation/` 为准。
