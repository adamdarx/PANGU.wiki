[English](where-to-go-next) | **中文**

# 下一步去哪里

你已经能够构建 PANGU、运行 Sod 并识别输出。接下来无需按目录从头读到尾，按自己的目标选择路径。

## 我想熟悉输入和结果

依次完成：

1. [修改输入文件](zh-modify-an-input-file)：复制输入、改变网格和算法并校验。
2. [绘制一维结果](zh-plot-one-dimensional-results)：把 CSV 变成密度、速度和压力曲线。
3. [输入文件结构](zh-input-file-anatomy)：理解每个 block 的职责。
4. [输出与 history](zh-outputs-and-history)：配置 HDF5、restart 和多个输出流。

## 我要运行流体问题

先阅读[流体力学模块](zh-hydrodynamics)，再从仓库样例选择：

- `sod.in`：一维激波；
- `linear_wave.in`：平滑声波与误差；
- `hydro_advection.in`：等温平流和被动标量；
- `blast.in`：二维爆炸、AMR、HDF5 和 restart；
- `kh.in`、`rt.in`：二维流体不稳定性。

## 我要运行 MHD

完成[运行 MHD 算例](zh-run-an-mhd-example)，并阅读[磁流体力学](zh-magnetohydrodynamics)和[受限输运 CT](zh-constrained-transport)。MHD 中的 `mhd.b_face` 与 cell-centered 输出含义不同，生产计算前务必理解两者。

## 我要用更多计算资源

- 多进程：[MPI 教程](zh-run-with-mpi)；
- 自适应网格：[AMR 用户指南](zh-adaptive-mesh-refinement)；
- NVIDIA GPU：[GPU 执行](zh-gpu-execution)；
- 长时间计算：[restart 教程](zh-continue-from-restart)。

## 我要理解算法

从[有限体积方法](zh-finite-volume-method)开始，再阅读重构、Riemann、显式积分和 CT。每个概念页都会链接到相应输入参数和源码位置。

## 我要开发新功能

从[源码树导览](zh-source-tree-tour)开始。增加一个问题生成器通常比增加新 package 更适合作为第一个贡献。提交前应运行与改动相关的格式、单元和回归测试。
