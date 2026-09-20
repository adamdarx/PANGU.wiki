[English](control-output-times) | **中文**

# 如何控制输出时刻

## 按物理时间

```

ini
<parthenon/output1>
file_type = hst
dt = 0.01
```

程序在完成时间步后满足触发条件时写出，因此实际 time 可能略晚于理想倍数。最终输出通常额外使用 `final` 标签。

## 按 cycle

```

ini
<parthenon/output1>
file_type = hst
dn = 10
```

同一 block 不同时设置有效 `dt` 和 `dn`。

## 禁用输出

保留 block 但不写：

```

sh
pangu -i case.in parthenon/output1/dt=-1
```

回归测试用此方法在无 HDF5 构建中禁用 `.phdf/.rhdf`。

## 多时刻精确比较

若必须三套程序在相同物理时刻输出，确保相同 CFL/dt 轨迹，或使用底层支持的输出时间控制；仅设置相同 `dt` 不保证不同算法恰好在相同 cycle 跨过触发点。比较时读取每个文件内 Time，而非假定编号对应。

## 临时触发

在运行目录创建空文件 `output_now` 可请求一次即时输出；写出后文件会被移除。它适合诊断，不能代替版本化输出计划。

完整类型见[输出与 History](zh-outputs-and-history)。
