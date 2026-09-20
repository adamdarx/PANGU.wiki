[English](run-your-first-simulation) | **中文**

# 运行第一次模拟

本教程使用 `input/hydro/sod.in` 运行一维 Sod 激波管。该问题在初始间断后形成稀疏波、接触间断和激波，非常适合确认可压缩流体求解器是否工作。

## 前置条件

- 已完成[安装与构建](zh-install-and-build)。
- `build-serial/src/pangu --check-input -i input/hydro/sod.in` 返回 PASS。
- 当前位于 PANGU 仓库根目录。

## 1. 建立独立运行目录

```

sh
mkdir -p run-sod
cd run-sod
```

独立目录可以避免输出污染源码，也让不同参数实验互不覆盖。`run-*` 已被仓库忽略。

## 2. 启动计算

```

sh
../build-serial/src/pangu -i ../input/hydro/sod.in
```

启动后会先显示已注册变量，再出现 `Setup complete, executing driver...`。每行进度中的关键量是：

```

text
cycle=12 time=2.1144e-02 dt=1.5625e-03 ...
```

- `cycle`：已经完成的离散时间步数；
- `time`：当前物理时间；
- `dt`：当前时间步；
- `zone-cycles/wsec_step`：本步吞吐率，只用于性能观察。

本输入在正式算法上应运行到 `time=0.2`，典型结束为 cycle 135。不同编译器和浮点求和顺序可能使性能数字变化，但不应改变停止目标。

## 3. 确认完成

成功时最后出现：

```

text
Driver completed.
time=2.00e-01 cycle=135
tlim=2.00e-01 nlim=10000
```

退出码应为 0。使用下面的命令检查文件：

```

sh
ls -lh
```

你应该看到：

- `sod.out1.hst`：随时间记录的全局质量、动量、能量和 FOFC 单元数；
- `pangu-hydro-final.csv`：终态的一维坐标、密度、速度和压力。

## 4. 做一个快速物理检查

```

sh
tail -n 1 sod.out1.hst
head -n 3 pangu-hydro-final.csv
```

history 终态质量约为 `0.5625`、x 动量约为 `0.18`、总能量约为 `1.375`。由于 x 边界是 outflow，动量可以因压力对边界做功而变化；质量和总能量在这一测试中保持。CSV 首行是字段名，随后 128 行对应 128 个 cell center。

如果程序未完成，保留终端输出和运行目录，转到[诊断失败运行](zh-diagnose-a-failed-run)。

下一步：[理解第一次输出](zh-understand-your-first-output)。
