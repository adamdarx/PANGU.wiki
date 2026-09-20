[English](resume-a-run) | **中文**

# 如何恢复一个运行

## 1. 找到正确 restart

```

sh
ls -lt *.rhdf
```

不要仅按名称猜时间；可用 HDF5/Parthenon reader 查看内部 Time/NCycle。保留原文件副本。

## 2. 检查二进制

```

sh
../build-hdf5/src/pangu --pangu-version
```

应与写 restart 的代码/变量布局兼容，且 HDF5 已启用。

## 3. 恢复并延长终点

```

sh
../build-hdf5/src/pangu -r case.out2.00010.rhdf \
  parthenon/time/tlim=1.0
```

日志应从保存的非零 time/cycle 开始。若立即结束，检查新 `tlim` 是否大于 restart time，以及 `nlim` 是否已达到。

## 4. 必要时更新输出

可在命令行覆盖输出频率：

```

sh
../build-hdf5/src/pangu -r case.out2.00010.rhdf \
  parthenon/time/tlim=1.0 \
  parthenon/output1/dt=0.02
```

## 5. 验证

检查恢复变量清单、首个 `dt`、最终场和约束。MHD 日志应恢复 `mhd.cons` 与 `mhd.b_face`。遇到变量/网格 mismatch 时不要强行修改文件，回到兼容版本。

完整概念见[Restart 与 Checkpoint](zh-restart-and-checkpoint)。
