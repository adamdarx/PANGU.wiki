[English](output-file-overview) | **中文**

# 输出文件总览

PANGU 的输出分为运行日志、history、场数据、restart 和问题专用轻量文件。分析前先确认文件类型，不要把 `.rhdf` 当普通场快照或把终态 CSV 当通用输出接口。

| 类型 | 常见名称 | 内容 | 主要用途 |
|---|---|---|---|
| 标准输出 | `run.log`（用户重定向） | cycle/time/dt、Mesh、性能、警告 | 运行诊断 |
| History | `*.hst` | 少量全局规约量 | 守恒、约束、时间轨迹 |
| HDF5 场 | `*.phdf` | 多块场与元数据 | 空间分析、图像、比较 |
| XDMF | `*.xdmf` | HDF5 可视化描述 | ParaView/VisIt 等 |
| Restart | `*.rhdf` | 独立状态、Mesh、输入、时间 | 恢复计算 |
| Hydro CSV | `pangu-hydro-final.csv` | 终态 cell primitive | 小型问题快速分析 |
| MHD CSV | `pangu-mhd-final.csv` | 终态 primitive、B、divB | 小型 MHD 快速检查 |
| 误差文件 | `pangu-*-errors.dat` | 解析误差范数 | 收敛测试 |

## 文件名中的编号

Parthenon 输出 block 的编号和可选 `id` 参与文件名。周期输出通常有零填充计数，结束时可能写 `final` 标签。不要用按字符串排序后“最后一个”无条件代表最大物理时间；读取文件内 `Time/NCycle` 元数据更可靠。

## 运行目录是事实边界

每个实验使用独立 `run-*` 目录。若在同一目录重复运行相同 basename，history 可能追加或输出被覆盖，导致混合两个实验。开始运行前记录目录清单，结束后按 time/cycle 核对。

## 选择什么输出

- 只看是否守恒：history；
- 看一维稳定问题终态：问题 CSV；
- 看任意变量、多维和中间时刻：HDF5；
- 继续计算：restart；
- 论文级可复现：输入、日志、版本、场输出、分析脚本共同保存。

后续：[History 文件](zh-history-files)、[场输出文件](zh-field-output-files)。
