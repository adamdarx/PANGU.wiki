[English](capability-and-limitations) | **中文**

# 能力与限制

| 功能 | 当前状态 | 主要限制 |
|---|---|---|
| Newtonian HD/MHD | 可用 | 无自引力与反应网络 |
| SRHD/SRMHD | 可用 | 需 `PHYSICS=sr` |
| CKS/MKS GRMHD | 可用 | geometry 组合在编译期固定 |
| Z4c/SYNC | 可用 | 需 `METRIC=z4c, MODE=sync`；TwoPuncturesC 可选 |
| Diffusion | 插件 | unsplit；RKL2 尚未接入 |
| Ohmic | 插件 | 常系数，要求 MHD |
| Viscosity | 插件 | 常系数各向同性模型 |
| Electron | 插件 | 相对论 MHD；暂不与 cooling 联用 |
| Radiation cooling | 插件 | GRMHD 目标厚度模型 |
| Radiation transport | 插件 | 当前限 Minkowski Hydro；angular flux 未实现 |

## 如何判断当前 executable

```

bash
pangu --pangu-version
pangu --list-plugins
pangu --check-input -i case.in
```

这三条命令分别回答“编译了什么物理装配”“编入了哪些插件”和“当前输入是否合法”。生产模拟还应运行对应 backend 和物理标签的 CTest。
