[English](boundary-condition-reference) | **中文**

# 边界条件参考

PANGU 稳定输入使用以下名称：

| 名称 | 行为概述 | 要求/注意 |
|---|---|---|
| `periodic` | inner 与 outer 拓扑连接 | 同一方向两侧必须同时 periodic |
| `outflow` | 默认流出/零梯度型填充 | 不保证阻止反向流入 |
| `reflecting` | Parthenon 默认反射边界 | 法向矢量分量按反射规则处理 |

六个 key：

```

text
ix1_bc ox1_bc
ix2_bc ox2_bc
ix3_bc ox3_bc
```

`i/o` 是 inner/outer，数字是坐标方向。

## 兼容名称

AthenaK 兼容 `translate` 模式会把 `reflect` 转成 `reflecting`。原生输入应直接写规范名称。

## 退化方向

当 `nx2=1` 或 `nx3=1` 时，正式输入通常为对应方向设置 periodic。这样该方向不引入实际物理壁面。

## 物理适用

- Sod/Brio–Wu x1：outflow；
- 平流、linear wave、KH、field loop、Orszag–Tang：周期方向 periodic；
- RT 上下：reflecting，横向 periodic。

Parthenon 还具有更高级/user 边界机制，但 PANGU 稳定应用未把所有底层 flag 注册为用户承诺。新增自定义边界需要 ApplicationInput/package 回调、Hydro/MHD 拓扑与 MPI 测试。
