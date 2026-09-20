[English](variable-metadata-and-topology) | **中文**

# 变量元数据与拓扑

Metadata 告诉 Parthenon 字段位于哪里、由谁推进、是否通信/输出/restart，以及 AMR 如何限制延拓。错误 metadata 可能在 Serial 单块上不暴露，却在 MPI/AMR/restart 失败。

## 常用 flag

| Flag | 含义 |
|---|---|
| `Cell` / `Face` / `Edge` | 数据拓扑位置 |
| `Independent` | 主演化状态 |
| `Derived` | 从其他字段计算 |
| `WithFluxes` | 为字段分配通量 |
| `FillGhost` | 参加 ghost 填充/交换 |
| `Restart` | restart 必需或保存 |
| `OneCopy` | 不为每个 stage 复制独立存储 |

## 稳定字段范例

`hydro.cons`：Cell + Independent + WithFluxes + FillGhost + Restart。`hydro.prim`：Cell + Derived。`mhd.b_face`：Face + Independent + WithFluxes + FillGhost + Restart。

## 分量标签

注册向量字段时给出稳定 component labels，使 HDF5/分析能区分 density、momentum、energy 或 B 分量。被动标量标签随 `nscalars` 生成。

## AMR operator

Cell conserved 使用 shared MinMod prolongation 与 average restriction。Face B 还需要 Tóth–Roe internal prolongation，edge flux/EMF 参与 CT correction。不能给 Face B 套用普通 cell 插值后期待保持 `divB`。

## 设计检查

- 是否真的需要独立存储？
- restart 后能否从 independent 重建 derived？
- 所有访问 stencil 是否有足够 ghost？
- MPI/AMR 是否需要通信？
- stage scratch 能否 OneCopy，还是会产生竞争？
- 输出字段标签是否稳定？

拓扑概念见[MeshBlock 与 Ghost Zone](zh-meshblocks-and-ghost-zones)。
