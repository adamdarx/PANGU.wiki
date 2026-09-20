[English](reading-output-with-python) | **中文**

# 使用 Python 读取输出

轻量 CSV 可用 Python 标准库；Parthenon HDF5 推荐使用仓库内的 `parthenon_tools.phdf`，它理解 block、坐标、ghost 和拓扑位置。

## CSV

```

python
import csv

with open("pangu-hydro-final.csv", newline="", encoding="utf-8") as stream:
    rows = list(csv.DictReader(stream))

x = [float(row["x"]) for row in rows]
rho = [float(row["density"]) for row in rows]
```

MHD CSV 可以同样读取 `B1/B2/B3/divB`。先打印 `rows[0].keys()`，避免猜测字段大小写。

## 安装/使用 Parthenon reader

reader 依赖 NumPy 与 h5py。可以在自己的虚拟环境中安装仓库包，或临时设置 Python 路径：

```

sh
export PYTHONPATH="$PWD/parthenon/scripts/python/packages/parthenon_tools:$PYTHONPATH"
```

然后：

```

python
from parthenon_tools.phdf import phdf

data = phdf("run-blast/blast.out1.final.phdf")
print(data.Time, data.NCycle, data.NumBlocks, data.MaxLevel)
print(data.Variables)

rho = data.Get("hydro.prim", flatten=False, interior=True)
print(rho.shape)
```

`hydro.prim` 含多个 component；结合文件中的 component labels 或[输出字段参考](zh-output-field-reference)选择密度、速度和压力。

## Face B

`Get()` 默认把 node/face/edge 量平均到 cell center。若需要原始 face topology：

```

python
bface = data.Get(
    "mhd.b_face",
    flatten=False,
    interior=True,
    average_to_cell_centers=False,
)
```

三个 face 分量的有效范围可能不同，不要假设它与 cell field 完全相同形状。

## 先检查再分析

脚本开头检查文件存在、time/cycle、变量名、有限值和数组形状。多时刻处理按文件内 `Time` 排序。AMR 数据应使用 block bounds/levels 进行空间定位，不要简单拼接。
