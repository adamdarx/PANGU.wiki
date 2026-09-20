[English](mpi-and-domain-decomposition) | **中文**

# MPI 与区域分解

Parthenon 按 MeshBlock 分配 MPI 工作。PANGU 的物理 kernel 在块内计算，Parthenon 负责 ghost、通量修正和跨 rank 通信。

## 块数决定基本并行度

对均匀二维网格，root block 数大致为：

```

text
(mesh nx1 / meshblock nx1) × (mesh nx2 / meshblock nx2)
```

128×64 全局网格、64×32 块尺寸得到四块。两个 rank 可各得约两块，四个 rank 可各得约一块。rank 多于块数不会产生有效强扩展。

AMR 会动态增加/减少 block，负载均衡可改变归属。`nbtotal` history 列和日志中的 Mesh structure 可帮助观察块数。

## 构建一致性

使用 MPI wrapper 编译：

```

sh
cmake -S . -B build-mpi \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DPANGU_ENABLE_MPI=ON \
  -DPANGU_ENABLE_HDF5=OFF
```

若同时使用 HDF5，必须确保 HDF5 与编译/启动所用 MPI ABI 兼容。串行 HDF5 可能能链接，却不适合预期的并行 I/O。

## 启动与覆盖

```

sh
mpiexec -n 4 build-mpi/src/pangu -i input/mhd/field_loop.in
```

集群上用调度器推荐的 `srun` 等替代。命令行覆盖会传给所有 rank，不要为不同 rank 提供不同输入。

## 正确性与性能分开检查

先以 1、2 个 rank 比较相同输入的 time/cycle、场和约束，确认分解不改变结果，再测强/弱扩展。性能测试应记录 rank 数、threads/rank、块布局、编译类型、CPU 绑定和输出是否开启。

## 常见问题

- 启动器与编译 MPI 不同：初始化失败或挂起。
- 块数不足：进程空闲或程序拒绝布局。
- 每块过小：ghost/通信占比过高。
- MPI+HDF5 不匹配：输出阶段失败。
- 在网络文件系统写过密快照：计算看似“卡住”。

入门操作见[MPI 教程](zh-run-with-mpi)。
