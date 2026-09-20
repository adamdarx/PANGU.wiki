[English](error-message-reference) | **中文**

# 错误信息参考

## 输入与参数

| 关键文本 | 含义 | 处理 |
|---|---|---|
| `No input file or restart file is specified` | 未给 `-i` 或 `-r` | 指定输入/restart |
| `Unknown PANGU input block <...>` | 严格模式遇到未知 block | 修正拼写或实现 schema |
| `Unknown parameter <block>/key` | PANGU-owned key 未注册 | 修正拼写/版本不匹配 |
| `Unsupported legacy parameter` | translate 模式不支持旧 key | 转换为原生输入 |
| `compatibility_mode must be` | 模式不是 native/translate | 使用合法值 |
| `Unknown problem_id` | registry 无该问题 | 查问题参考/版本 |

## Hydro/MHD 组合

| 关键文本 | 原因 |
|---|---|
| `Not enough ghost zones for reconstruction` | PPM/PPMC 通常需至少 3，其他至少 2 |
| `Isothermal Hydro does not support the HLLC` | 非法 EOS–Riemann 组合 |
| `gamma must be greater than one` | ideal EOS gamma 无效 |
| `cfl must be in (0, 1]` | CFL 非正或大于 1 |
| `floors must be positive` | density/pressure floor 非正 |
| `nscalars must be non-negative` | 标量数量非法 |

## Mesh 与边界

| 关键文本 | 原因/处理 |
|---|---|
| `both sides must be periodic` | 一个方向仅一侧 periodic | 两侧配对 |
| Mesh/block size 相关错误 | 全局尺寸、块尺寸、层级不一致 | 从均匀单块缩小检查 |

## Restart/HDF5

| 关键文本 | 原因/处理 |
|---|---|
| `Unsupported restart file format` | `-r` 文件不是支持格式 | 使用 `.rhdf` |
| `HDF5 is required for restarts` | 构建关闭 HDF5 | 重新配置 HDF5 build |
| `Mesh size shouldn't change on restart` | 覆盖了不兼容网格 | 使用原 Mesh |
| `Mismatch ... fields` | 变量布局/版本不兼容 | 回到写文件版本 |

## GPU/MPI

`cudaErrorInsufficientDriver` 常表示 toolkit/驱动不匹配或容器无设备。MPI 初始化 socket/PMIx 错误通常来自运行环境或启动器，不一定是物理代码。先分别验证最小 CUDA/MPI 程序和 1-rank PANGU。

错误上下文不足时见[诊断失败运行](zh-diagnose-a-failed-run)。
