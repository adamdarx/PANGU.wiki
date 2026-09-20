[English](history-files) | **中文**

# History 文件

History 是纯文本时间序列。第一部分注释给出列编号与名称，后续每行对应一个输出时刻。

## 读取

```

sh
head -n 3 sod.out1.hst
tail -n 5 sod.out1.hst
```

以空白分隔读取时应跳过 `#` 开头的注释。NumPy 示例：

```

python
import numpy as np

data = np.loadtxt("sod.out1.hst", comments="#")
time = data[:, 0]
dt = data[:, 1]
cycle = data[:, 2].astype(int)
```

字段索引不要硬编码到长期脚本，最好解析表头或为明确版本写出列名映射，因为不同 package/EOS 会改变 history 列。例如 isothermal 不提供独立总能量列。

## Hydro 字段

- `hydro_mass`；
- `hydro_momentum_1/2/3`；
- ideal EOS 的 `hydro_energy`；
- `hydro_fofc_cells`。

## MHD 字段

- `mhd_mass`、三方向动量、ideal 总能量；
- `mhd_max_abs_divb`；
- `mhd_fofc_cells`。

## 怎样解释变化

总量变化可能来自物理边界、显式源项、floor/FOFC、AMR/离散误差或程序错误。先写出控制体积分关系，不要看到非零差就直接下“非守恒”结论。

`nbtotal` 在 AMR 中反映块数变化。`dt` 突然下降可能来自更细层出现、更大波速、强梯度或状态接近 floor。把这三列与场快照时间对齐能快速定位异常。

## 精度限制

History 默认文本精度可能不足以证明舍入级等价。严格参考比较应使用高精度场文件或专门输出，不要对五位有效数字的 `.hst` 做 `1e-12` 门禁。

守恒分析见[检查守恒量](zh-checking-conservation)。
