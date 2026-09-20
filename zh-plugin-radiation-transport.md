[English](plugin-radiation-transport) | **中文**

# Radiation Transport 插件

`radiation_transport` 推进离散角方向的辐射强度，并从角积分构造辐射能量和通量矩。当前实现要求 Minkowski geometry、Hydro package，且拒绝 MHD 和 `radiation_cooling`。

## 离散角与矩

插件由 `nlevel` 构造 geodesic angular grid。每个方向 $a$ 保存 $I_a$ 和固体角权重 $w_a$，派生矩为

$$
E_r=\sum_a w_a I_a,\qquad
F_r^i=\sum_a w_a n_a^i I_a.
$$

`radiation.intensity` 是带通量、ghost、AMR 和 restart metadata 的独立变量；`radiation.moments` 是由强度重新计算的派生量。

## Stage 图

每个 RK stage 依次计算角向输运通量、AMR flux correction、强度守恒更新、可选 beam source、流体更新与辐射—流体耦合。`fixed_fluid=true` 时流体状态只被携带，不执行流体守恒更新。

## 输入骨架

```

ini
<plugins>
enabled = radiation_transport

<radiation>
nlevel = 2
rotate_geo = true
angular_fluxes = false
reconstruct = plm
rad_source = true
fixed_fluid = false
affect_fluid = true
power_opacity = false
kappa_a = 0.0
kappa_s = 0.0
kappa_p = 0.0
arad = 1.0
```

`reconstruct` 必须是注册表中声明支持 radiation transport 的方法。当前 `angular_fluxes=true` 尚未实现，会在初始化阶段拒绝。

## Beam source

```

ini
<radiation>
beam_source = true
dii_dt = 1.0

<problem>
pos_1 = 0.0
pos_2 = 0.0
pos_3 = 0.0
dir_1 = 1.0
dir_2 = 0.0
dir_3 = 0.0
width = 0.1
spread = 5.0
```

Beam rate 必须非负，宽度必须为正，张角位于 $(0,360]$ 度。插件提供输运能力；beam、shadow、hohlraum 等 problem generator 仍属于 PANGU 的 `src/pgen/`，不是插件自带测试问题。
