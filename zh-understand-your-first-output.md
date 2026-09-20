[English](understand-your-first-output) | **中文**

# 理解第一次输出

完成 Sod 教程后，`run-sod/` 中有一个随时间变化的 history 文件和一个终态 CSV。两者回答不同问题：history 用于观察全局量和运行轨迹，CSV 用于查看空间结构。

## History 文件

打开文件头：

```

sh
head -n 4 sod.out1.hst
```

典型表头为：

```

text
# [1]=time [2]=dt [3]=cycle [4]=nbtotal [5]=hydro_mass ...
```

| 列 | 含义 |
|---|---|
| `time` | 当前模拟时间 |
| `dt` | 写出该行时的时间步 |
| `cycle` | 时间步编号 |
| `nbtotal` | 当前 MeshBlock 总数；AMR 运行中可能变化 |
| `hydro_mass` | 体积加权总质量 |
| `hydro_momentum_1..3` | 三方向总动量 |
| `hydro_energy` | 理想 EOS 下的总能量 |
| `hydro_fofc_cells` | 本次统计中触发一阶通量修正的单元数 |

输入中 `<parthenon/output1>` 的 `dt = 0.02` 表示按物理时间间隔请求 history 输出。实际行时间可能略晚于整数倍，因为普通输出发生在完成一个时间步后。

## 终态 CSV

```

sh
head -n 5 pangu-hydro-final.csv
wc -l pangu-hydro-final.csv
```

CSV 表头为：

```

text
x,y,z,density,velocity1,velocity2,velocity3,pressure
```

总行数应为 129：一行表头加 128 个 cell。`x` 是 cell center，不是 cell face。Sod 问题只沿 x 变化，因此 `y=z=0`，横向速度为零。

终态 CSV 是 PANGU 的问题回调产生的轻量分析文件，不是通用 Parthenon 输出。多维场、任意变量和中间时刻应使用 HDF5 输出；详见[场输出文件](zh-field-output-files)。

## 日志中的警告怎么看

运行可能提示某个“desired field”未给出，例如非 AMR 输入缺少 `numlevel`。这类 warning 不等于失败。真正的失败通常会有 `PANGU fatal error`、`PARTHENON_FAIL` 或非零退出码。不要只凭是否出现 warning 判断结果，应同时检查最终 `Driver completed`、目标 time/cycle 和输出文件。

## 下一步

- 想看到空间剖面：[绘制一维结果](zh-plot-one-dimensional-results)。
- 想理解输入每一段：[输入文件结构](zh-input-file-anatomy)。
- 想保留多个场快照：[输出与 history](zh-outputs-and-history)。
- 想检查质量和能量：[检查守恒量](zh-checking-conservation)。
