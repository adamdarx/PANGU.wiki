[English](meshblocks-and-ghost-zones) | **中文**

# MeshBlock 与 Ghost Zone

Mesh 是全局计算域；MeshBlock 是 Parthenon 调度、通信和 AMR 的基本网格块。每块保存内部 cell 与环绕它们的 ghost zone。

## 为什么需要分块

- 把工作分给多个 MPI rank 或设备 kernel；
- 只在块边界交换必要数据；
- 让 AMR 以块为单位细化和去细化；
- 支持负载均衡和任务并行。

块数由全局尺寸与块尺寸决定。例如 128×64 全局网格和 64×32 MeshBlock 产生四个 root block。

## Ghost zone 做什么

块边缘的重构 stencil 需要邻块或物理边界外的数据。Parthenon 在 stage 中交换独立字段并调用物理边界；PANGU 通量 kernel 随后可以像访问本地数组一样访问 stencil。

重构宽度决定最少 ghost：DC/PLM 当前要求 2，PPM/PPMC 要求 3。MHD edge EMF 在多维还会访问扩展 stencil，但 package 已按算法检查基本要求。

## Ghost 不是物理输出

默认 HDF5 只写内部 cell。调试时 Parthenon 可选择输出 ghost，但重复块边界和物理填充值不能按普通场直接拼接分析。

## AMR 中的 ghost

同层邻块直接交换；不同层需要限制/延拓。cell conserved、face B 和 edge flux 的拓扑不同，因此各自 refinement operator 不同。普通用户不必手写通信，但必须选择合理块大小和 AMR 设置。

用户配置见[网格与坐标](zh-mesh-and-coordinates)。
