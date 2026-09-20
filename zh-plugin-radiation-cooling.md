[English](plugin-radiation-cooling) | **中文**

# Radiation Cooling 插件

`radiation_cooling` 为固定背景 GRMHD 提供协变的目标厚度冷却。它拥有源项、诊断量、累计能量和 restart 字段，与 `electron`、`radiation_transport` 互斥。

## 目标状态

局部轨道角速度与目标内能定义为

$$
\Omega=\frac{1}{r^{3/2}+a},\qquad
u_{\rm target}=\frac{\rho\,[h(r\Omega)]^2}{\gamma-1},
$$

其中 $h$ 是 `h_target`，$a$ 是黑洞自旋。冷却时间为

$$
t_{\rm cool}=\frac{\beta_{\rm cool}}{\Omega}.
$$

只对 $u>u_{\rm target}$ 的部分冷却。一个 stage 的本征时步是 $\Delta\tau=\Delta t/u^t$，实际移除比例为

$$
f=1-\exp\left[-R(t)\frac{\Delta\tau}{t_{\rm cool}}\right],
$$

其中启动函数 $R=x^2(3-2x)$，$x$ 为截断到 $[0,1]$ 的 `(time-start_time)/ramp_time`。

## 协变源项

源项取 $S_\nu=-\Lambda u_\nu$。PANGU 推进 $\sqrt{-g}T^t{}_\nu$，因此守恒量增量为

$$
\Delta U_\nu=-\sqrt{-g}\,\Delta u\,u^t u_\nu.
$$

更新前会用 C2P 可恢复性限制增量，避免冷却产生不可恢复状态。

## 输入

```

ini
<plugins>
enabled = radiation_cooling

<radiation>
model = target_thickness
h_target = 0.1
beta_cool = 0.6283185307179586
start_time = 0.0
ramp_time = 100.0
rho_min = 1.0e-6
sigma_max = 10.0
bound_only = true
track_energy = true
```

插件跳过 excision、低密度、高磁化、非束缚及已经低于目标内能的 cell。`radiation.cooling_mask` 记录具体原因；累计移除能量保存在 restart 字段中。
