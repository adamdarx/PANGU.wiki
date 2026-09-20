[English](time-integration-and-cfl) | **中文**

# 时间积分与 CFL

PANGU 使用 Parthenon MultiStageDriver 推进显式 stage。空间离散给出右端项，时间积分器把多个 stage 组合成一个完整时间步。

## 停止条件

```

ini
<parthenon/time>
integrator = rk2
tlim = 0.2
nlim = 10000
```

达到物理时间 `tlim` 或 cycle 上限 `nlim` 时结束。生产输入应同时设置二者：`tlim` 定义科学目标，`nlim` 防止异常小时间步无限运行。

## CFL 的作用

Hydro 使用 `<hydro>/cfl`，MHD 使用 `<mhd>/cfl`。程序根据 cell 宽度、流速和声速/快速磁声速估计稳定时间步。简化地说：

```

text
dt ~ CFL × cell_size / maximum_characteristic_speed
```

多维实现会组合各方向传播率，因此二维/三维的稳定步长通常比同样最小 cell 宽度的一维更小。

## 推荐做法

- 先沿用正式输入中的 CFL：Hydro 常见 0.25–0.4，MHD 示例为 0.3。
- 出现 NaN、负状态或时间步剧烈缩小时，不要只靠无限降低 CFL 掩盖输入/边界错误。
- 做严格对比时保持相同 CFL、网格、算法与终止条件。
- 改变分辨率后预期 cycle 数近似按最小 cell 宽度反比增加。

## 积分器

正式输入主要使用 `rk2`（Heun 二阶法），严格比较也以 RK2 为常用基线。Parthenon 还提供 RK1、VL2、RK3、RK4、RK34 等 low-storage 方法，但并非所有组合都已成为 PANGU 稳定验证矩阵。生产研究在切换积分器前应运行问题回归和收敛测试。

## 强制时间步

测试脚本可能使用 `parthenon/time/dt_force` 让连续与 restart 走完全相同的步长。它适合确定性验证，不是一般生产配置。固定步长若大于稳定限制会使模拟失败。

时间积分原理见[显式时间积分器](zh-explicit-time-integrators)。
