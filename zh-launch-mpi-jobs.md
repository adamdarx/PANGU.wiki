[English](launch-mpi-jobs) | **中文**

# 如何启动 MPI 作业

## 本地两 rank

```

sh
mkdir -p run-field-loop-mpi2
cd run-field-loop-mpi2
mpiexec -n 2 ../build-mpi/src/pangu -i ../input/mhd/field_loop.in \
  parthenon/time/tlim=0.01
```

确保二进制版本输出 `MPI=1`，且输入至少产生两个 MeshBlock。

## Slurm 示例

站点命令不同，常见形式为：

```

sh
srun --ntasks=4 ./build-mpi/src/pangu -i input/mhd/field_loop.in
```

提交脚本还需资源、时限、模块和工作目录；遵循所在中心文档，不要盲目复制开发机 `mpiexec`。

## 输出到日志

```

sh
mpiexec -n 2 ../build-mpi/src/pangu -i ../input/hydro/sod.in > run.log 2>&1
```

后台或队列运行时保留退出码和调度器状态。日志最后出现 `Driver completed` 才表示数值 driver 正常结束。

## 诊断挂起

先用 `--check-input` 单 rank，随后 1-rank MPI，再 2-rank 短运行。检查启动器/编译 MPI 是否一致、主机网络、rank 数是否超过块数、物理边界和 HDF5 是否在输出阶段卡住。

概念见[MPI 与区域分解](zh-mpi-and-domain-decomposition)。
