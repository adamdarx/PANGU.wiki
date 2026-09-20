[English](field-output-files) | **中文**

# 场输出文件

PANGU 当前通用场输出是 Parthenon HDF5 `.phdf`。它保存多个 MeshBlock、坐标、层级、time/cycle、变量分量标签和选定字段。

## 配置

```

ini
<parthenon/output1>
file_type = hdf5
dt = 0.01
variables = hydro.cons,hydro.prim,hydro.fofc
write_xdmf = true
```

需要构建时 `PANGU_ENABLE_HDF5=ON`。`variables` 应使用注册字段名；不存在的变量可能被底层忽略，因此运行后必须检查实际 Variables 列表。

## 多块数组

未展平数组通常组织为：

```

text
[NumBlocks, tensor_components, Nz, Ny, Nx]
```

具体 component 维度取决于字段。AMR 文件中的各 block 可能处于不同 level，不能仅按 block 顺序把数组 reshape 成一个均匀全局矩阵。

## Cell、Face 与 Edge

Hydro fields 位于 cell。MHD `mhd.b_face` 位于 face，三个拓扑元素的形状不同。Parthenon Python reader 默认可把 face/edge 量平均到 cell center 便于可视化；严格 CT 检查应关闭这种平均并读取原始拓扑。

## 元数据优先

读取时至少核对：`Time`、`NCycle`、`NumDims`、`NumBlocks`、`MaxLevel`、`MeshBlockSize` 和 Variables。比较两个快照前还要核对坐标与层级，不要只比较同名数组形状。

## `.phdf` 与 `.rhdf`

`.phdf` 可以只选少量变量、可降为 single precision，面向分析；`.rhdf` 强制保留恢复所需独立状态和原生精度。使用 `-r` 只能从支持的 restart 格式恢复。

Python 示例见[使用 Python 读取输出](zh-reading-output-with-python)。
