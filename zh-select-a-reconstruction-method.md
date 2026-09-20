[English](select-a-reconstruction-method) | **中文**

# 如何选择重构方法

## 适用场景

你已经有可运行 Hydro/MHD 输入，希望在稳健性与数值耗散之间调整。

## 修改

Hydro：

```

ini
<hydro>
reconstruct = plm
```

MHD：

```

ini
<mhd>
reconstruct = plm
```

合法值为 `dc`、`plm`、`ppm`/`ppm4`、`ppmc`/`athenapk_ppm`。

## 同步设置 ghost

DC/PLM 至少 `nghost=2`，PPM/PPMC 至少 `nghost=3`：

```

ini
<parthenon/mesh>
nghost = 3
```

忘记提高时输入校验会报告 ghost 不足。

## 先用命令行试验

```

sh
build-serial/src/pangu --check-input -i input/hydro/sod.in \
  parthenon/mesh/nghost=3 hydro/reconstruct=ppm
```

校验通过后在独立目录短运行。比较方法时固定网格、Riemann、CFL、EOS 和终止时间。

## 怎样判断更合适

- 平滑问题：比较 L1/L2/L∞ 与收敛阶；
- 激波问题：检查非物理振荡、接触宽度、FOFC 和正性；
- MHD：同时检查 `divB`；
- 性能：高阶 stencil 计算/通信更多，单独测 wall time。

概念解释见[重构](zh-reconstruction)。
