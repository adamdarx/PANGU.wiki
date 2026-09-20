[English](constrained-transport) | **中文**

# 受限输运（Constrained Transport）

理想 MHD 要求 `∇·B=0`。CT 通过把磁通放在 face、把电场放在 edge，并用离散 curl 更新磁通，使离散 `div(curl)` 代数抵消。

## 变量位置

在三维笛卡尔网格中：

```

text
B1 位于 x1-face
B2 位于 x2-face
B3 位于 x3-face
E1/E2/E3 位于相应方向 edge
流体守恒量与 primitive 位于 cell center
```

这种 staggered topology 是算法的一部分，不只是存储细节。

## 从通量到磁场更新

1. MHD Riemann solver 在每个 face 产生流体通量和横向电场；
2. GS07 corner-EMF 组合相邻 face/cell 信息，得到 edge 电场；
3. 每个 face B 用围绕该面的 edge EMF 离散环量更新；
4. cell B 由更新后的相邻 face 平均；
5. `mhd.divb` 用 face flux 差除以 cell 尺寸/体积计算。

## 为什么不使用 GLM 替代

GLM 把散度误差作为额外波传播/阻尼，变量布局和离散轨迹与 face CT 不同。它可以是有效的 MHD 方法，但不能作为 PANGU–AthenaK CT 算法对齐的替代证据。

## 多块与 AMR

共享 face 必须通信一致；coarse-fine 边界需要兼容的 face prolongation/restriction 和 edge EMF correction。否则每块内部低 `divB` 也可能在接口产生误差。验证时应同时覆盖 MPI、动态 AMR 和 restart 路径。

## 用户应监控什么

- history 的 `mhd_max_abs_divb`；
- 场输出 `mhd.divb` 的最大值和空间位置；
- restart 前后 `mhd.b_face` 是否恢复；
- AMR 接口附近是否出现散度峰；
- 物理解是否合理，而不只看散度。

模块页：[Magnetohydrodynamics](zh-magnetohydrodynamics)。
