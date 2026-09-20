**English** | [中文](zh-plugin-electron)

# Electron plugin

`electron` evolves electron entropy on a relativistic-MHD fluid and assigns numerically dissipated heat to electrons. It requires `fluid.mhd` and rejects Newtonian MHD and configurations with ordinary passive scalars.

The plugin stores a total-entropy proxy $K_{\rm tot}$ and electron entropy $K_e$ for every enabled model. It evolves $U_K=DK$, where $D$ is conserved fluid density, so entropy uses the fluid mass flux. The difference between total-energy and adiabatic-entropy updates estimates dissipative heat $Q$, followed by

$$
\Delta u_e=f_e Q.
$$

| Input key | Model | Main variables |
|---|---|---|
| `constant` | Constant fraction | `fel_constant` |
| `howes` | Howes fit | $\beta_p,T_p/T_e$ |
| `kawazura` | Kawazura fit | $\beta_p,T_p/T_e$ |
| `werner` | Werner fit | Magnetization and temperature state |
| `rowan` | Rowan fit | Magnetization and plasma state |
| `sharma` | Sharma fit | Temperature ratio |

Every model returns $0\le f_e\le1$. Multiple models may run side by side for comparison; their fractions are not summed to modify the total fluid energy repeatedly.

```ini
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

At least one heating model is required. `gamma_e` and `gamma_p` must exceed 1; heat fractions lie in $[0,1]$. Restart does not currently support `reinitialize=true`. The plugin conflicts with `radiation_cooling` until both share a unified energy ledger.
