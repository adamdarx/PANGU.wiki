[English](glossary) | **中文**

# 术语表

| 术语 | 定义 |
|---|---|
| AMR | Adaptive Mesh Refinement，自适应网格细化 |
| Cell center | 单元中心，Hydro/MHD 流体状态所在位置 |
| CFL | 根据传播速度与网格尺度限制显式时间步的条件 |
| Conserved | 守恒变量，如密度、动量密度、总能量 |
| CT | Constrained Transport，用 face B/edge EMF 保持离散无散约束 |
| Derived | 从 independent 状态重新计算的字段 |
| EOS | Equation of State，状态方程 |
| EMF | Electromotive Force；理想 MHD 中与电场/`-v×B` 相关 |
| Face-centered | 位于 cell 面；PANGU CT 磁场的独立位置 |
| FOFC | First-Order Flux Correction；坏候选单元邻面退回 DC+LLF |
| Ghost zone | 块外围供 stencil/边界通信使用的附加 cell |
| GLM | 通过额外清理波处理磁场散度的方法；不同于 face CT |
| History | 少量全局规约量的文本时间序列 |
| Independent | 真实演化、通信和 restart 的状态字段 |
| Kokkos | PANGU/Parthenon 使用的性能可移植执行与内存抽象 |
| Mesh | 全局计算域和其块/层级结构 |
| MeshBlock | Parthenon 调度、MPI 和 AMR 的基本网格块 |
| Package | 注册参数、字段、metadata 和回调的运行时模块 |
| PHDF | Parthenon HDF5 分析场输出，后缀 `.phdf` |
| Primitive | 原始变量，如密度、速度、压力 |
| Problem generator | 根据输入在 MeshBlock 上构造初值的回调 |
| Reconstruction | 从 cell average 估计 face 左右状态 |
| Riemann solver | 根据 face 左右状态计算数值通量 |
| Restart | 从 checkpoint 恢复 Mesh、状态、time/cycle 并继续 |
| RHDF | Parthenon HDF5 restart 文件，后缀 `.rhdf` |
| Stage | 多级显式时间积分中的一个子更新 |
| Topology | Cell/Face/Edge 等离散数据位置 |
