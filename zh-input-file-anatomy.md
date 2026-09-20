[English](input-file-anatomy) | **中文**

# 输入文件结构

PANGU 输入由 `<block>` 和 `key = value` 组成。空行和以 `#` 开头的内容用于阅读，不改变数值。下面用 Sod 输入解释最常见的 block。

## 作业与 PANGU 行为

```

ini
<parthenon/job>
problem_id = sod

<pangu>
strict_parameters = true
compatibility_mode = native
```

`problem_id` 决定问题生成器和 Hydro/MHD package。严格模式会拒绝未知 PANGU block/key，能捕获拼写错误。`native` 表示使用 PANGU/Parthenon 原生 block；`translate` 用于有限的 AthenaK 旧输入兼容。

## 全局网格

```

ini
<parthenon/mesh>
refinement = none
nghost = 2
nx1 = 128
x1min = -0.5
x1max = 0.5
ix1_bc = outflow
ox1_bc = outflow
```

`nx1` 是整个 x1 方向的 root-grid cell 数，`x1min/x1max` 是物理范围，`i/o` 分别表示 inner/outer。二维和三维使用对应的 x2/x3 参数。即使某方向只有一个 cell，正式输入也显式写出范围和边界，便于阅读和兼容。

## MeshBlock

```

ini
<parthenon/meshblock>
nx1 = 64
nx2 = 1
nx3 = 1
```

MeshBlock 是计算和通信分块。全局 128 cells、每块 64 cells，得到两个 root block。各方向全局尺寸通常应能被块尺寸整除；块太小会增加 ghost/通信开销，太大则降低并行度。

## 时间

```

ini
<parthenon/time>
integrator = rk2
tlim = 0.2
nlim = 10000
ncycle_out_mesh = 20
```

运行在达到 `tlim` 或 `nlim` 之一时停止。`ncycle_out_mesh` 控制每隔多少 cycle 打印 Mesh 结构，不是场输出频率。

## 物理 package

```

ini
<hydro>
eos = ideal
gamma = 1.4
reconstruct = dc
rsolver = hlle
cfl = 0.4
fofc = true
```

Hydro 和 MHD 各自有参数 block。不要在 MHD 输入中用 `<hydro>` 替代 `<mhd>`。算法组合有约束，例如 isothermal Hydro 不支持 HLLC。

## 问题参数

```

ini
<problem>
x0 = 0.0
density_left = 1.0
pressure_left = 1.0
density_right = 0.125
pressure_right = 0.1
```

同一 `<problem>` 名称下的合法 key 由问题生成器解释。不同 `problem_id` 会读取不同子集。

## 输出

```

ini
<parthenon/output1>
file_type = hst
dt = 0.02
```

输出 block 的数字用于区分多个独立输出流。`dt` 是模拟时间间隔；`dn` 可按 cycle 控制，但同一 block 只能选择一种频率。

## 命令行覆盖

```

sh
pangu -i case.in parthenon/time/tlim=0.05 hydro/cfl=0.2
```

覆盖只影响本次运行。参数名必须是 `block/key=value`，不能省略 block。正式实验应保存最终输入与完整命令。

完整表格见[输入参数参考](zh-input-parameter-reference)。
