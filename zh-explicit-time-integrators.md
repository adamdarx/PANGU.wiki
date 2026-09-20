[English](explicit-time-integrators) | **中文**

# 显式时间积分器

空间离散把偏微分方程变成 `dU/dt = L(U)`。显式 Runge–Kutta 方法用若干 stage 评估 `L`，不求解全局隐式方程，因此易并行，但时间步受 CFL 和扩散稳定性限制。

## RK2 的直观形式

Heun RK2 可理解为先预测再校正：

```

text
U*      = U^n + dt L(U^n)
U^{n+1} = 1/2 U^n + 1/2 [U* + dt L(U*)]
```

PANGU 的实现使用 Parthenon low-storage integrator 系数和 `base/current/next/dUdt` 容器，但数学目标等价于相应 RK 方法。

## 每个 stage 内发生什么

1. 计算当前状态的方向通量；
2. 可选 FOFC 替换危险 face；
3. 执行多块/AMR 通量修正；
4. 计算 cell 通量散度；MHD 同时计算 face curl；
5. 与 base 状态按系数组合并更新；
6. 交换边界，应用源项，刷新 derived；
7. 最终 stage 估计下一时间步和 AMR 标记。

## 方法选择

稳定输入使用 `rk2`。Parthenon 提供 RK1、VL2、RK3、RK4、RK34 等 low-storage 方案；方法名可被底层识别不代表它已进入 PANGU 每个物理组合的正式验证矩阵。

时间阶必须与空间误差一起评估。使用 PPM 空间重构但只用一阶时间积分，整体误差可能被时间部分限制。

用户配置见[时间积分与 CFL](zh-time-integration-and-cfl)。
