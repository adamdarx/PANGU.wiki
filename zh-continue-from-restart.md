[English](continue-from-restart) | **中文**

# 教程：从 restart 继续运行

restart 文件保存网格、时间、输入和标记为 Restart 的独立变量。PANGU 的 HDF5 restart 使用 `.rhdf`，需要构建时启用 HDF5。

## 1. 构建 HDF5 版本

以下示例关闭 MPI，便于本地学习；你的 HDF5 安装必须能被 CMake 找到。

```

sh
cmake -S . -B build-hdf5 \
  -DCMAKE_BUILD_TYPE=Release \
  -DPANGU_ENABLE_MPI=OFF \
  -DPANGU_ENABLE_HDF5=ON
cmake --build build-hdf5 -j2
```

如果 HDF5 位于非标准路径，添加 `-DHDF5_ROOT=/path/to/hdf5`。

## 2. 产生一个 restart

`input/hydro/blast.in` 已包含 HDF5、restart 和 history 输出。为缩短教程，覆盖网格和终止时间：

```

sh
mkdir -p run-blast-restart
cd run-blast-restart
../build-hdf5/src/pangu -i ../input/hydro/blast.in \
  parthenon/mesh/refinement=none \
  parthenon/mesh/nx1=16 parthenon/mesh/nx2=16 \
  parthenon/meshblock/nx1=16 parthenon/meshblock/nx2=16 \
  parthenon/time/tlim=0.01 \
  parthenon/output1/dt=0.01 \
  parthenon/output2/dt=0.01
```

完成后检查：

```

sh
ls *.phdf *.rhdf *.hst
```

`.phdf` 用于分析，`.rhdf` 用于恢复；两者不能混用。

## 3. 从最后一个 restart 继续

先确认实际文件名，再执行：

```

sh
../build-hdf5/src/pangu -r blast.out2.final.rhdf \
  parthenon/time/tlim=0.02
```

不同 Parthenon 版本的 final restart 命名可能略有不同，所以不要盲目复制文件名。`-r` 从 restart 中读取原输入和状态，后面的 `parthenon/time/tlim=0.02` 覆盖新的停止时间。

日志应明确识别 restart，并从保存的非零 time/cycle 继续，而不是重新从 `time=0` 生成初值。

## 4. 安全检查

- 不要改变 Mesh 物理范围或 MeshBlock 尺寸；restart reader 会拒绝不一致网格。
- 使用与写文件兼容的物理 package 和变量布局。
- 继续运行前复制关键 restart；同名输出计数由 restart 内信息恢复，但错误覆盖仍可能发生。
- 对正式计算，比较“连续跑到终点”和“中断后恢复到终点”的场与 history。

更完整说明见[Restart 与 checkpoint](zh-restart-and-checkpoint)。
