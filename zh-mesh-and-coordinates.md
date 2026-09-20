[English](mesh-and-coordinates) | **中文**

# 网格与坐标

PANGU 当前稳定问题使用 Parthenon 的均匀笛卡尔网格。全局 Mesh 描述物理域，MeshBlock 将它切成可调度、可通信和可细化的块。

## 维度如何确定

一个方向的全局 cell 数大于 1 时，该方向参与空间更新。典型一维输入仍写 `nx2=1`、`nx3=1`；二维输入令 `nx1,nx2>1` 且 `nx3=1`。

```

ini
<parthenon/mesh>
nx1 = 128
x1min = 0.0
x1max = 1.0
nx2 = 64
x2min = -0.5
x2max = 0.5
nx3 = 1
x3min = -0.5
x3max = 0.5
```

均匀 x1 cell 宽度为 `(x1max-x1min)/nx1`。CSV 中的 `x,y,z` 是 cell center；MHD 的 `mhd.b_face` 则位于相应 cell face。

## 全局网格与块尺寸

```

ini
<parthenon/meshblock>
nx1 = 64
nx2 = 32
nx3 = 1
```

上例的 128×64 全局网格会形成 2×2=4 个 root MeshBlock。MPI 和 GPU 的工作粒度都受块布局影响。进行性能实验时，先保证每个 rank 至少有一个 block，并保持问题物理设置不变。

## Ghost zone

`nghost` 是每个块边缘的幽灵层数。当前 Hydro/MHD 的 DC 与 PLM 至少需要 2，PPM/PPMC 至少需要 3。更多 ghost 会增加内存和通信，不会自动提高精度。

## AMR 层级

```

ini
refinement = adaptive
numlevel = 2
```

`numlevel=2` 允许 root 层加一个更细层。PANGU Hydro/MHD 当前用密度梯度判断 refine/derefine，Parthenon 负责树结构、数据迁移、限制/延拓和通量修正。详见[自适应网格](zh-adaptive-mesh-refinement)。

## 网格选择建议

1. 先用粗网格确认输入和物理行为。
2. 至少使用三个分辨率检查感兴趣量是否收敛。
3. 不要只增加全局 cells 而保持固定单块，导致块过大和并行度不足。
4. 对 PPM/PPMC 同步提高 `nghost`。
5. 比较不同程序时必须统一 cell center、范围、块布局敏感选项和初值采样。

边界配置见[初始和边界条件](zh-initial-and-boundary-conditions)。
