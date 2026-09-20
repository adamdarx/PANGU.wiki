[English](finite-volume-method) | **中文**

# 有限体积方法

PANGU 的 Hydro/MHD 把每个 cell 内的守恒量看作体积平均值，通过 cell face 上的数值通量更新它们。有限体积方法的核心优点是：相邻 cell 共享同一个 face 通量，因此内部 face 的流出与流入离散相消。

## 一维更新

对守恒律

```

text
∂U/∂t + ∂F(U)/∂x = S(U)
```

cell `i` 的半离散更新可写为：

```

text
dU_i/dt = -(F_{i+1/2} - F_{i-1/2}) / Δx_i + S_i
```

多维情况把各方向 face 通量差相加。非均匀/一般网格中使用 face area 与 cell volume；PANGU 通过 Parthenon coordinates 接口取得这些几何量。

## 一次通量更新的步骤

1. 从独立 conserved 恢复 derived primitive；
2. 在每个 face 两侧重构左/右状态；
3. Riemann 求解器根据两侧状态产生数值通量；
4. Parthenon 处理多块/AMR 通量修正；
5. driver 计算通量散度并按时间积分 stage 更新；
6. 应用源项、边界交换并估计下一 `dt`。

Hydro 的 conserved flux 与 MHD 的流体 flux 都采用这一结构。MHD 磁场不直接作为普通 cell conserved 更新，而使用 edge EMF 的离散 curl 更新 face B。

## 守恒不等于所有全局量恒定

若边界有非零通量或源项，域内总量会改变。判断守恒时应比较总量变化与边界/源项贡献。数值 floor、FOFC、AMR 和输出规约也需要明确其作用。

## 精度由多部分共同决定

高阶重构不足以单独保证高阶整体精度；时间积分、初值采样、边界、限制器、网格和问题光滑性都会影响。间断处为避免振荡，实际局部阶数通常降低。

相关页面：[重构](zh-reconstruction)、[Riemann 求解器](zh-riemann-solvers)、[显式时间积分](zh-explicit-time-integrators)。
