[English](initial-and-boundary-conditions) | **中文**

# 初始和边界条件

问题生成器在 `time=0` 为每个 cell/face 设置初值；边界条件在随后每个 stage 的 ghost exchange 中维持域边缘状态。正确初值配错误边界，仍会得到错误模拟。

## 当前常用边界

| 名称 | 含义 | 常见问题 |
|---|---|---|
| `periodic` | inner 与 outer 互相连接 | 平流、线性波、KH、field loop |
| `outflow` | 零梯度式流出 | Sod、Brio–Wu 激波管 |
| `reflecting` | 法向分量按反射规则处理 | RT 的上下边界 |

PANGU 注册了 Parthenon 默认 reflecting boundary。周期边界必须成对设置，同一方向不能一侧 periodic、另一侧非 periodic。

```

ini
ix1_bc = outflow
ox1_bc = outflow
ix2_bc = periodic
ox2_bc = periodic
```

`ix1` 是 inner x1，`ox1` 是 outer x1。不要把 `i` 理解为数组下标。

## 退化方向

一维问题的 x2/x3 只有一个 cell，通常设置 periodic。这避免在不参与演化的方向引入物理边界。二维问题的 x3 同理。

## 初值的离散位置

Hydro 问题生成器在 cell center 设置 primitive/conserved。CT MHD 还必须在 face 上初始化磁场，再由 face 值计算 cell-centered B。若自行增加 MHD 问题，不能只设置 `mhd.b_cell`；真正演化的独立磁场是 `mhd.b_face`。

## 选择边界时问什么

- 物理域是否代表一个周期盒？
- 波或流体是否会在模拟时间内碰到边界？
- outflow 是否可能发生反向流入？
- 反射边界需要哪一动量/磁场分量改变符号？
- 边界是否会向域内注入/移除质量、动量或能量？

守恒量变化必须结合边界通量解释。Sod 的 outflow 域在压力作用下总动量变化并不等于守恒算法失效。

专题步骤见[改变边界条件](zh-change-boundary-conditions)。
