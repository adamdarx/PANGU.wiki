[English](input-parameter-reference) | **中文**

# 输入参数参考

本页列出常用 PANGU-owned 参数。`parthenon/*` 的高级选项由 Parthenon 提供；这里只记录 PANGU 示例依赖的核心子集。类型/默认值以源码 `GetOrAdd*` 为准。

## `<pangu>`

| Key | 类型 | 默认 | 说明 |
|---|---|---:|---|
| `strict_parameters` | bool | `true` | 拒绝未知 PANGU block/key |
| `check_input_only` | bool | `false` | 输入中启用仅校验模式 |
| `compatibility_mode` | string | `translate` | `translate` 或 `native` |

## `<advection>`

| Key | 类型 | 默认 | 约束/说明 |
|---|---|---:|---|
| `cfl` | real | 0.4 | `(0,1]` |
| `vx`,`vy`,`vz` | real | 1.0, 0.5, 0.0 | 常平流速度 |
| `profile` | string | `gaussian` | 初始 profile |
| `amplitude` | real | 1.0 | 扰动幅度 |
| `radius` | real | 0.14 | profile 尺度，正 |
| `refine_tolerance` | real | 0.25 | AMR refine |
| `derefine_tolerance` | real | 0.05 | AMR derefine |
| `compute_error` | bool | `true` | 终态解析误差 |

## `<hydro>`（稳定）

| Key | 类型 | 默认 | 合法值/约束 |
|---|---|---:|---|
| `eos` | string | `ideal` | `ideal`,`adiabatic`,`isothermal` |
| `reconstruct` | string | `plm` | `dc`,`plm`,`ppm/ppm4`,`ppmc/athenapk_ppm` |
| `rsolver` | string | `hllc` | `llf`,`hlle`,`hllc`,`roe` |
| `gamma` | real | 1.4 | `>1` |
| `iso_sound_speed` | real | 1.0 | `>0` |
| `cfl` | real | 0.4 | `(0,1]` |
| `density_floor` | real | `1e-12` | `>0` |
| `pressure_floor` | real | `1e-12` | `>0` |
| `nscalars` | int | 0 | `>=0` |
| `fofc` | bool | `true` | 一阶通量修正 |
| `accel1/2/3` | real | 0 | 常加速度 |
| `refine_tolerance` | real | 0.2 | 密度梯度 refine |
| `derefine_tolerance` | real | 0.05 | 密度梯度 derefine |

isothermal 不支持 HLLC。DC/PLM 需要 `nghost>=2`，PPM/PPMC `>=3`。

## `<mhd>`（稳定）

| Key | 类型 | 默认 | 合法值/约束 |
|---|---|---:|---|
| `eos` | string | `ideal` | ideal/adiabatic/isothermal |
| `reconstruct` | string | `plm` | 同 Hydro |
| `rsolver` | string | `hlle` | `llf`,`hlle`,`hlld` |
| `gamma` | real | 5/3 | `>1` |
| `iso_sound_speed` | real | 1.0 | `>0` |
| `cfl` | real | 0.3 | `(0,1]` |
| `density_floor` | real | `1e-12` | `>0` |
| `pressure_floor` | real | `1e-12` | `>0` |
| `nscalars` | int | 0 | `>=0` |
| `fofc` | bool | `true` | CT 一致 FOFC |
| `refine_tolerance` | real | 0.25 | AMR refine |
| `derefine_tolerance` | real | 0.05 | AMR derefine |

## 核心 `<parthenon/...>`

| Block/Key | 说明 |
|---|---|
| `parthenon/job/problem_id` | 问题注册名 |
| `parthenon/mesh/nx1..3` | 全局 cell 数 |
| `parthenon/mesh/x*min,x*max` | 物理范围 |
| `parthenon/mesh/i/o x*_bc` | 六个边界 |
| `parthenon/mesh/nghost` | ghost 层数 |
| `parthenon/mesh/refinement` | `none`/`adaptive` |
| `parthenon/mesh/numlevel` | AMR 层数 |
| `parthenon/meshblock/nx1..3` | 每块 cell 数 |
| `parthenon/time/integrator` | 如 `rk2` |
| `parthenon/time/tlim,nlim` | 时间/cycle 停止条件 |
| `parthenon/time/ncycle_out_mesh` | Mesh 日志周期 |
| `parthenon/outputN/file_type` | `hst`,`hdf5`,`rst` |
| `parthenon/outputN/dt` 或 `dn` | 输出频率 |
| `parthenon/outputN/variables` | HDF5 字段列表 |

## 插件参数

插件选择位于 `<plugins>/enabled`。Diffusion、Ohmic 和 viscosity 使用 `<plugin/name>`；electron 与 radiation 为保持输入/restart 名称稳定，分别使用 `<electrons>` 与 `<radiation>`。完整参数、默认值和约束见各[官方插件页面](zh-plugins)。
