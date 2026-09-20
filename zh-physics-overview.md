[English](physics-overview) | **中文**

# 物理功能总览

PANGU 在编译期选择相对论与 geometry 装配，在运行时按 `problem_id` 选择问题，并通过插件启用可选物理。

| 系统 | 主要能力 |
|---|---|
| Newtonian HD | ideal/isothermal EOS、被动标量、源项、AMR、FOFC |
| Newtonian MHD | ideal/isothermal EOS、面心 CT、cell/face magnetic field、FOFC |
| SRHD/SRMHD | 激波、线性波与相对论状态恢复 |
| 固定背景 GR | CKS dynamic 与 MKS static 的 GRHD/GRMHD |
| 动态时空 | Z4c/SYNC 的 GRHD/GRMHD、TOV、puncture 与 AMR |

## 编译期装配

```

text
PHYSICS=sr

PHYSICS=gr, METRIC=cks, MODE=dynamic
PHYSICS=gr, METRIC=mks, MODE=static
PHYSICS=gr, METRIC=z4c, MODE=sync
```

编译期装配让 Geometry、primitive recovery、Riemann solver 和时间步 estimator 以具体类型进入 GPU kernel。运行时输入不能把一个 SR 可执行文件变成 GR 可执行文件。

## 可选物理

Diffusion、Ohmic、viscosity、electron 和两个 radiation backend 位于 [插件系统](zh-plugins)。插件可以运行时启用，但必须已经编入当前 executable，且满足物理 capability。
