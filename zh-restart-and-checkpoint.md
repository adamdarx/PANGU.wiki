[English](restart-and-checkpoint) | **中文**

# Restart 与 Checkpoint

Checkpoint 是运行中定期保存的可恢复状态；restart 是从该状态重建 Mesh、变量、时间和输入并继续推进的过程。PANGU 使用 Parthenon HDF5 restart 文件 `.rhdf`。

## 写出 restart

构建时必须 `PANGU_ENABLE_HDF5=ON`，输入中增加：

```

ini
<parthenon/output2>
file_type = rst
dt = 0.1
```

restart 自动选择标有 Independent 或 Restart metadata 的字段。Hydro 至少保存 `hydro.cons`；MHD 同时保存 `mhd.cons` 和真正演化的面心 `mhd.b_face`。derived primitive、cell B 和 `divB` 会在恢复后重算。

## 恢复命令

```

sh
build-hdf5/src/pangu -r /path/to/case.out2.00010.rhdf \
  parthenon/time/tlim=2.0
```

restart 内嵌原输入，因此不需要 `-i`。可以在命令行覆盖新的 `tlim`；若同时给 `-r` 与 `-i`，先读 restart 内输入，再用指定输入更新/增加参数。

## 哪些内容不应随意改变

- Mesh 物理范围和 MeshBlock 尺寸；
- 物理 package 与独立变量布局；
- 精度、HDF5 格式和不兼容的代码版本；
- 会改变问题语义但未记录的算法参数。

允许改变并不等于科学上合理。延长 `tlim`、调整输出频率通常安全；切换 EOS 或变量数通常不安全。

## 验证恢复连续性

重要计算应做一次缩短版试验：A 路径连续运行到终点；B 路径在中间写 restart，恢复后到相同终点。比较最终场、history、cycle/time 和约束。即使仓库测试覆盖了代表路径，你自己的新物理和新版本仍需重新验证。

## 作业墙钟策略

设置 restart 间隔小于队列墙钟的一小部分，并用 `-t HH:MM:SS` 给程序预留写 final 文件时间。不要只依赖调度器强制终止瞬间写文件。

操作步骤见[从 restart 继续](zh-continue-from-restart)。
