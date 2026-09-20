[English](configure-amr) | **中文**

# 如何配置 AMR

## 1. 从均匀网格开始

先确保 `refinement=none` 的粗网格运行正确。AMR 会增加接口和动态布局，不能用来掩盖基础输入问题。

## 2. 开启层级

```

ini
<parthenon/mesh>
refinement = adaptive
numlevel = 2
```

## 3. 设置判据

Hydro：

```

ini
<hydro>
refine_tolerance = 0.15
derefine_tolerance = 0.02
```

MHD 使用同名 `<mhd>` 参数。保持 `derefine_tolerance < refine_tolerance`，形成滞回。

## 4. 检查块变化

设置：

```

ini
<parthenon/time>
ncycle_out_mesh = 5
```

日志会周期打印各层 MeshBlock 数，history `nbtotal` 也可绘图。若一开始整个域最高细化，阈值可能过低；若目标结构从不细化，可能过高或判据不适合。

## 5. 验证

- 与高分辨率均匀网格比较；
- 检查 coarse-fine 接口无伪影；
- 对 MHD 监控最大 `divB`；
- 用 MPI 运行多块代表路径；
- 写 restart 并恢复动态层级。

可从 `input/hydro/blast.in` 学习完整配置。原理见[自适应网格细化](zh-adaptive-mesh-refinement)。
