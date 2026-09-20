[English](run-with-mpi) | **中文**

# 教程：使用 MPI 运行

本教程构建 MPI 版本，并用两个 rank 运行一个多 MeshBlock 的 Sod 问题。MPI 版本最好使用 MPI wrapper 编译器，例如 `mpicxx`。

## 1. 检查 MPI

```

sh
mpicxx --version
mpiexec --version
```

若集群使用模块系统，先加载同一套编译器、MPI 和可选 HDF5。不要混用不同 MPI 实现的编译器和启动器。

## 2. 配置 MPI 构建

不需要 HDF5 时：

```

sh
cmake -S . -B build-mpi \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DPANGU_ENABLE_MPI=ON \
  -DPANGU_ENABLE_HDF5=OFF
cmake --build build-mpi -j2
```

运行版本检查：

```

sh
build-mpi/src/pangu --pangu-version
```

## 3. 用两个 rank 运行

```

sh
mkdir -p run-sod-mpi2
cd run-sod-mpi2
mpiexec -n 2 ../build-mpi/src/pangu -i ../input/hydro/sod.in \
  parthenon/time/tlim=0.02
```

Sod 输入有两个 MeshBlock，因此两个 rank 都能获得工作。若总 MeshBlock 少于 rank 数，Parthenon 通常无法给每个 rank 分配有效工作；先通过全局网格与 MeshBlock 尺寸计算块数。

## 4. 确认 MPI 路径

输入校验输出中的 `backends` 应显示 `MPI=1`。运行日志由 rank 0 输出主进度；history 由框架汇总写出，问题回调产生的轻量终态 CSV 则使用 `rank%05d` 后缀避免各 rank 冲突。通用并行分析优先使用 HDF5。程序到达目标时间且退出码为 0，是最基本成功条件。

## 5. 与 Serial 比较

为避免旧文件干扰，在另一个目录用相同输入和覆盖运行 Serial。比较最终 CSV 时，先按坐标排序。浮点归约顺序可能导致全局统计的末位差异，但同一确定性问题的场解应高度一致。

## 集群注意事项

实际集群可能使用 `srun`、`jsrun` 或供应商启动器。调度器中的 CPU/GPU 绑定、rank 数和环境模块由站点决定；把 `mpiexec -n 2` 替换成站点推荐命令，不要照搬开发机路径。

更多说明见[MPI 与区域分解](zh-mpi-and-domain-decomposition)。
