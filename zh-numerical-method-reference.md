[English](numerical-method-reference) | **中文**

# 数值方法参考

配置值必须按输入接口写成小写；正文中的算法名统一写成大写。

## 重构方法

| 算法 | 配置值 | Newtonian ghost | 相对论 ghost | 主要适用范围 |
|---|---|---:|---:|---|
| DC | `dc` | 2 | 2 | Hydro、部分 MHD 路径、辐射输运 |
| PLM | `plm` | 2 | 2 | Hydro、MHD、相对论、被动输运、辐射输运 |
| PPM | `ppm` 或 `ppm4` | 3 | 4 | Hydro、MHD、SRHD、SRMHD |
| PPMC | `ppmc` | 3 | 3 | Newtonian Hydro、SRHD |
| WENO-Z | `wenoz` | 3 | 3 | Hydro、MHD、SRHD、SRMHD |

`ppm4` 是 `ppm` 的兼容别名；PPM 与 PPMC 是不同实现。能力限制由 `src/reconstruct/registry.h` 定义，选择不支持的组合会明确报错。

## Riemann 求解器

| 物理系统 | 支持的算法 |
|---|---|
| Newtonian Hydro | LLF、HLLE、HLLC、Roe |
| Newtonian MHD | LLF、HLLE、HLLD |
| SRHD / GRHD | LLF、HLLE |
| SRMHD / GRMHD | LLF、HLLE |

等温闭合不支持 HLLC，但支持表中其他相应 Newtonian 求解器。`none`（兼容值 `advect`）只用于没有 Riemann 通量的运动学路径，不会分派求解器。FOFC 对所有物理系统均使用 DC 与 LLF 作为一阶回退。

具体波速和通量表达式见[Riemann 求解器](zh-riemann-solvers)，重构公式见[重构](zh-reconstruction)。

## 时间积分与时间步

严格比较推荐使用 `rk2`。CFL 上限还取决于构建时 `ESTIMATOR`：`light` 使用全局最快特征速度的保守尺度，`wave` 累加各方向逆穿越时间。两者会产生不同时间步序列，因此复现实验必须同时记录积分器、CFL 和 `ESTIMATOR`。
