[English](plot-one-dimensional-results) | **中文**

# 教程：绘制一维结果

本教程使用 Python 标准库读取 CSV，并用 Matplotlib 绘制 Sod 的密度、速度和压力。PANGU 本体不依赖 Matplotlib；它只用于后处理。

## 前置条件

你已经完成 Sod 教程，当前目录 `run-sod/` 中有 `pangu-hydro-final.csv`。检查 Python：

```

sh
python3 --version
python3 -c "import matplotlib; print(matplotlib.__version__)"
```

若第二条失败，请在你自己的 Python 环境中安装 Matplotlib；不要把环境目录创建在源码树中。

## 创建绘图脚本

在 `run-sod/` 中新建 `plot_sod.py`，内容如下：

```

python
import csv
import matplotlib.pyplot as plt

with open("pangu-hydro-final.csv", newline="", encoding="utf-8") as stream:
    rows = list(csv.DictReader(stream))

x = [float(row["x"]) for row in rows]
density = [float(row["density"]) for row in rows]
velocity = [float(row["velocity1"]) for row in rows]
pressure = [float(row["pressure"]) for row in rows]

fig, axes = plt.subplots(3, 1, sharex=True, figsize=(7, 8))
axes[0].plot(x, density)
axes[0].set_ylabel("density")
axes[1].plot(x, velocity)
axes[1].set_ylabel("velocity1")
axes[2].plot(x, pressure)
axes[2].set_ylabel("pressure")
axes[2].set_xlabel("x")
fig.tight_layout()
fig.savefig("sod.png", dpi=160)
```

运行：

```

sh
python3 plot_sod.py
ls -lh sod.png
```

## 如何读图

密度曲线包含稀疏波、接触间断和激波；速度在波后为正；压力跨接触间断连续。若整条曲线仍是初始左右常数，可能读取了初态文件或运行在 `t=0` 结束。若出现 NaN、负密度或负压力，应首先检查运行是否正常完成。

## 比较两个运行

将脚本中的文件名改成命令行参数，或把另一个运行的 CSV 读入后使用不同线型叠加。比较不同网格时不要直接逐行相减，因为坐标数量不同；先插值到公共坐标或与解析解分别计算误差。

HDF5 场数据的结构不同，见[使用 Python 读取输出](zh-reading-output-with-python)。
