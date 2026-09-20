[English](change-boundary-conditions) | **中文**

# 如何改变边界条件

## 找到目标方向

每个方向有 inner/outer 两面：

```

ini
ix1_bc = outflow
ox1_bc = outflow
ix2_bc = periodic
ox2_bc = periodic
ix3_bc = periodic
ox3_bc = periodic
```

稳定用户输入常用 `periodic`、`outflow`、`reflecting`。

## 周期边界必须成对

若 `ix1_bc=periodic`，`ox1_bc` 也必须 periodic。底层 Mesh 会拒绝不成对配置。

## 修改后如何验证

1. `--check-input` 捕获名称和网格问题；
2. 缩短 `tlim`，运行到波接触边界前后；
3. 查看边界附近密度、压力、速度/磁场；
4. 解释总质量/动量/能量的边界通量；
5. MHD 检查 `divB`。

## 常见误用

- 把 outflow 当作保证“只出不进”的物理阀门；
- 在周期域只改一侧；
- RT 等需要反射壁的问题改成 outflow 后仍按原解析预期解释；
- 把具有额外物理映射的边界条件误写成普通 periodic。

边界含义见[初始和边界条件](zh-initial-and-boundary-conditions)。
