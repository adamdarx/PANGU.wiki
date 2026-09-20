[English](sod-shock-tube) | **中文**

# 教程：Sod 激波管

本教程不只启动程序，还带你把输入、数值方法和结果联系起来。预计 10–15 分钟；使用最小 Serial 构建即可。

## 学习目标

完成后你将能够：识别一维问题的网格设置；理解左右状态；知道 DC、HLLE、RK2 和 CFL 在哪里配置；从 history 与 CSV 判断运行是否合理。

## 1. 校验输入

在仓库根目录执行：

```

sh
build-serial/src/pangu --check-input -i input/hydro/sod.in
```

`Input validation: PASS` 表示 block、参数名、算法组合和 ghost zone 要求均已通过，但尚未推进模拟。

## 2. 阅读关键设置

`input/hydro/sod.in` 定义了：

- x 范围 `[-0.5, 0.5]`，128 个 cell，两个 64-cell MeshBlock；
- x 两端 outflow，退化的 y/z 方向 periodic；
- 理想气体 `gamma=1.4`；
- 分段常数重构 `dc`、HLLE Riemann 求解器、RK2；
- 初始间断在 `x0=0`；左态 `(rho,p,v)=(1,1,0)`，右态 `(0.125,0.1,0)`；
- 运行到 `tlim=0.2`，history 间隔为 0.02。

## 3. 运行

```

sh
mkdir -p run-sod
cd run-sod
../build-serial/src/pangu -i ../input/hydro/sod.in
```

已验证基线运行 135 cycle 到 `t=0.2`。运行中的 `dt` 从约 `2.64e-3` 降至约 `1.43e-3`，原因是间断演化后最大局部特征速度改变，CFL 条件相应调整时间步。

## 4. 解释终态结构

使用文本先检查数据范围：

```

sh
head -n 2 pangu-hydro-final.csv
tail -n 2 pangu-hydro-final.csv
```

从左到右应依次看到：左侧未扰动区、向左传播的稀疏扇、接触间断、向右传播的激波、右侧未扰动区。密度在接触间断处跳变，而压力和速度跨接触面连续；这一区别是识别 Sod 解结构的关键。

## 5. 检查全局量

```

sh
tail -n 1 sod.out1.hst
```

正式配置的终态总质量约 `0.5625`，x 动量约 `0.18`，总能量约 `1.375`，`hydro_fofc_cells` 为 0。FOFC 为 0 表示这个稳健配置未需要用一阶通量替换修复候选坏状态。

## 6. 尝试命令行覆盖

回到仓库根目录并建立短算例：

```

sh
cd ..
mkdir -p run-sod-short
cd run-sod-short
../build-serial/src/pangu -i ../input/hydro/sod.in \
  parthenon/mesh/nx1=64 \
  parthenon/meshblock/nx1=64 \
  parthenon/time/tlim=0.05
```

命令行 `block/key=value` 会覆盖输入文件。它适合临时扫描；正式研究配置应复制输入并纳入版本管理。

下一步：[绘制一维结果](zh-plot-one-dimensional-results)或[修改输入文件](zh-modify-an-input-file)。
