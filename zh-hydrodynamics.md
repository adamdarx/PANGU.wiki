[English](hydrodynamics) | **中文**

# Newtonian Hydrodynamics

PANGU 的稳定 Hydro package 求解无粘可压缩 Euler 方程，并支持 ideal/adiabatic 与 isothermal 两类 EOS、被动标量、常加速度、FOFC 和基于密度梯度的 AMR。

## 演化变量

理想气体守恒状态为：

```

text
U = [rho, rho v1, rho v2, rho v3, E]
E = p/(gamma-1) + 1/2 rho |v|^2
```

primitive 为 `[rho,v1,v2,v3,p]`。等温模式不演化总能量，压力由 `p = rho c_s^2` 得到。被动标量在守恒状态中以标量密度演化，在 primitive 中表示有界质量分数。

## 数值方法

- 重构：DC、PLM、AthenaK PPM4（`ppm`/`ppm4`）、AthenaPK PPMC（`ppmc`）；
- Riemann：LLF、HLLE、HLLC、Roe；
- 时间步：基于各方向 `|v|+c_s` 的 CFL；
- 稳定性：正密度/压力 floor，FOFC 将坏候选单元邻面替换为 DC+LLF；
- AMR：归一化密度梯度判据。

等温模式支持 LLF、HLLE、Roe，不支持 HLLC。PPM/PPMC 至少需要 3 个 ghost，DC/PLM 至少 2 个。

## 输入骨架

```

ini
<hydro>
physics = newtonian
eos = ideal
gamma = 1.4
reconstruct = plm
rsolver = hlle
cfl = 0.4
density_floor = 1.0e-12
pressure_floor = 1.0e-12
fofc = true
nscalars = 0
```

`physics` 必须与 executable 的编译期装配一致；普通 Newtonian 输入可以省略该行。

## 问题生成器

| 问题 | 主要物理 |
|---|---|
| Sod | 激波、接触间断、稀疏波 |
| Hydro advection | 等温密度/标量平流 |
| Linear wave | 小振幅声波与误差 |
| Blast | 二维强压爆炸与 AMR |
| KH | 剪切不稳定性和标量 |
| RT | 密度反转、常加速度和反射边界 |

## 输出与诊断

字段为 `hydro.cons`、`hydro.prim`、`hydro.fofc`。history 提供质量、三方向动量、理想模式总能量和 FOFC cell 数。问题结束时写 `pangu-hydro-final.csv`；平滑波/平流还可写解析误差文件。

## 使用限制

核心 Hydro 求解 ideal/isothermal Euler。热扩散、viscosity 与 radiation transport 通过插件加入；当前不包含自引力或反应网络。

入门：[Sod 教程](zh-sod-shock-tube)。
