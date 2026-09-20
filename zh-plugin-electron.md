[English](plugin-electron) | **中文**

# Electron 插件

`electron` 在相对论 MHD 流体上推进电子熵，并把数值耗散产生的热量按模型分配给电子。它要求 `fluid.mhd`，拒绝 Newtonian MHD 和已有普通被动标量的配置。

## 状态量

插件保存总熵代理 $K_{\rm tot}$ 和每个启用模型的电子熵 $K_e$。守恒变量写成

$$
U_K=D K,
$$

其中 $D$ 是流体守恒密度，因此电子分量复用流体质量通量并保持严格被动输运。每个 stage 中先随流体推进熵，再根据总能量更新与绝热熵更新之差估计耗散热 $Q$，最后执行

$$
\Delta u_e=f_e\,Q,
$$

并把电子内能变化转换回 $K_e$。

## 加热模型

| 输入键 | 模型 | 主要自变量 |
|---|---|---|
| `constant` | 常数分配 | `fel_constant` |
| `howes` | Howes 拟合 | $\beta_p,T_p/T_e$ |
| `kawazura` | Kawazura 拟合 | $\beta_p,T_p/T_e$ |
| `werner` | Werner 拟合 | 磁化和温度状态 |
| `rowan` | Rowan 拟合 | 磁化和等离子体状态 |
| `sharma` | Sharma 拟合 | 温度比 |

所有模型返回 $0\le f_e\le1$。同一次运行可以启用多个模型；它们共享同一 MHD 背景并分别输出电子熵，便于比较，不会把多个 $f_e$ 相加后重复修改流体总能量。

## 输入示例

```

ini
<plugins>
enabled = electron

<electrons>
enabled = true
heating = true
gamma_e = 1.3333333333333333
gamma_p = 1.6666666666666667
fel_0 = 0.01
constant = true
howes = true
kawazura = false
werner = false
rowan = false
sharma = false
enforce_positive_dissipation = true
suppress_highb_heat = true
sigma_heat_cutoff = 1.0
limit_kel = true
tp_over_te_min = 1.0e-3
tp_over_te_max = 1.0e3
```

至少要启用一种加热模型。`gamma_e`、`gamma_p` 必须大于 1；`fel_0` 和 `fel_constant` 位于 $[0,1]$。当前 restart 不支持 `reinitialize=true`。

## 限制

- 当前不能与 `radiation_cooling` 同时启用，因为二者尚未共享统一的能量账本。
- 电子加热要求能够区分守恒总能量更新和绝热更新；外部改变流体能量的源项必须显式声明耦合方式。
- `suppress_highb_heat` 只抑制高磁化区的耗散分配，不关闭电子熵的被动输运。
