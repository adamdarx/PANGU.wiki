[English](adaptive-mesh-refinement) | **中文**

# 自适应网格细化（AMR）

AMR 用更细 cell 覆盖变化剧烈区域，同时保留其他区域的粗网格。PANGU Hydro/MHD 提供密度梯度标记，Parthenon 管理树、块迁移、ghost、限制/延拓和 coarse-fine 通量修正。

## 启用 AMR

```

ini
<parthenon/mesh>
refinement = adaptive
numlevel = 2
```

`numlevel=2` 表示 root 层加一个细化层。每次细化在活动维度中按 2 倍提高线性分辨率。

物理 block 中设置阈值：

```

ini
<hydro>
refine_tolerance = 0.15
derefine_tolerance = 0.02
```

当前判据取归一化中心密度梯度的最大方向分量：超过 refine 阈值则细化，低于 derefine 阈值则建议去细化，介于两者保持。两个阈值之间的滞回可减少反复抖动。

## 从 blast 学习

`input/hydro/blast.in` 使用 32×32 root grid、16×16 block、两层 AMR。正式运行从四个 root block 细化到 16 个 block。它还输出 HDF5 和 restart，因此需要 HDF5 构建；无 HDF5 时可在命令行禁用相关输出：

```

sh
build-serial/src/pangu -i input/hydro/blast.in \
  parthenon/output1/dt=-1 \
  parthenon/output2/dt=-1
```

## MHD 特别要求

CT MHD 除 cell 守恒量外还有 face B 和 edge EMF。实现使用平均限制、MinMod shared prolongation、Tóth–Roe internal prolongation 与 edge EMF correction 保持 coarse-fine 接口的一致性。评估 MHD AMR 时必须同时监控 `mhd_max_abs_divb`。

## 使用建议

1. 先在均匀网格上验证问题与边界。
2. 用场图检查细化区域是否覆盖目标结构。
3. 扫描阈值，避免整个域永久最高细化或频繁 refine/derefine。
4. 与高分辨率均匀网格比较感兴趣量。
5. 记录随时间的 `nbtotal` 与约束。

配置步骤见[配置 AMR](zh-configure-amr)。
