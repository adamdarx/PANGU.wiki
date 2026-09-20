[English](outputs-and-history) | **中文**

# 输出与 History

每个 `<parthenon/outputN>` block 是一条独立输出流。你可以同时写 history、场数据和 restart，并为它们设置不同频率。

## 输出类型

| `file_type` | 后缀 | 目的 | 是否需要 HDF5 |
|---|---|---|---|
| `hst` | `.hst` | 少量全局统计随时间变化 | 否 |
| `hdf5` | `.phdf`，常伴 `.xdmf` | 分块场数据分析 | 是 |
| `rst` | `.rhdf` | 完整独立状态恢复 | 是 |

PANGU 构建中明确禁用了 OpenPMD，因此本 Wiki 不把 Parthenon 的 OpenPMD 功能描述为当前 PANGU 可用输出。

## 一个完整示例

```

ini
<parthenon/output1>
file_type = hdf5
dt = 0.01
variables = hydro.cons,hydro.prim,hydro.fofc

<parthenon/output2>
file_type = rst
dt = 0.05

<parthenon/output3>
file_type = hst
dt = 0.005
```

`dt` 按模拟时间触发，`dn` 按 cycle 触发，同一 block 只选一个。将 `dt` 和 `dn` 设为负数可禁用一个保留在模板中的输出块。

## History 内容

Hydro 自动注册质量、三方向动量、理想 EOS 下的能量和 FOFC 单元数。MHD 另外注册最大 `|divB|`。history 是体积加权或全局规约后的少量数字，适合监控，不足以重建空间结构。

## HDF5 变量选择

`variables` 使用注册字段名：

```

ini
variables = mhd.cons,mhd.prim,mhd.b_cell,mhd.divb
```

若不确定字段名，查[输出字段参考](zh-output-field-reference)。场输出可以包含 derived 字段；restart 则强制保存 Independent/Restart 字段并使用模拟原生精度。

## 输出频率的代价

输出过密会增加存储和 I/O 等待，尤其是 3D MPI 计算。先估计单快照大小与快照数；restart 频率按可接受重算时间决定，分析快照按科学时间尺度决定，history 可以更密。

## 临时触发与最终输出

Parthenon 支持在运行目录创建 `output_now` 触发一次即时输出；收到墙钟限制信号或 `-t HH:MM:SS` 时会尝试写 `final` 输出并退出。`now`/`final` 标签可能在后续触发时被覆盖，不能代替定期 checkpoint 策略。

文件细节见[输出文件总览](zh-output-file-overview)。
