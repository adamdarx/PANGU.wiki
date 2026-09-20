[English](run-an-mhd-example) | **中文**

# 教程：运行 Brio–Wu MHD 激波管

Brio–Wu 是一维磁流体激波管。它同时演化流体守恒量和面心磁场，是进入 PANGU CT MHD 的最短路径。最小 Serial 构建即可运行 history 和终态 CSV。

## 1. 校验配置

在仓库根目录执行：

```

sh
build-serial/src/pangu --check-input -i input/mhd/brio_wu.in
```

输入使用 ideal EOS、`gamma=2`、PLM、HLLE、CFL 0.3 和 RK2。初始纵向磁场 `B1=0.75`，横向磁场从左侧 `+1` 跳到右侧 `-1`。

## 2. 先做一次短运行

```

sh
mkdir -p run-brio-wu
cd run-brio-wu
../build-serial/src/pangu -i ../input/mhd/brio_wu.in \
  parthenon/time/tlim=0.01 \
  parthenon/output1/dt=1.0
```

已验证配置在约 16 cycle 到达 `t=0.01`。成功后生成 `pangu-mhd-final.csv`；输入中 history 间隔被临时覆盖为 1.0，因此只需关注终态。

## 3. 检查磁场散度

```

sh
head -n 2 pangu-mhd-final.csv
```

MHD CSV 除密度、速度和压力外，还包含 `B1`、`B2`、`B3` 与 `divB`。可以用下面的 Python 单行检查最大绝对散度：

```

sh
python3 -c "import csv; r=list(csv.DictReader(open('pangu-mhd-final.csv'))); print(max(abs(float(x['divB'])) for x in r))"
```

一维 CT 问题的 `divB` 应接近机器舍入误差。不要把 `divB` 很小误解为整个解必然正确，它只验证无散约束的一部分。

## 4. 运行完整输入

移除命令行的短时间覆盖即可推进到 `t=0.1`：

```

sh
../build-serial/src/pangu -i ../input/mhd/brio_wu.in
```

新的运行会覆盖同名轻量输出。要保留短运行，请为不同实验建立不同 `run-*` 目录。

## 5. 进一步选择

- `input/mhd/cpaw.in`：平滑圆偏振 Alfvén 波，适合做收敛测试；
- `input/mhd/field_loop.in`：二维磁场环平流，适合检查 CT 与多块通信；
- `input/mhd/orszag_tang.in`：二维非线性涡旋与激波相互作用。

下一步：[磁流体力学模块](zh-magnetohydrodynamics)和[受限输运 CT](zh-constrained-transport)。
