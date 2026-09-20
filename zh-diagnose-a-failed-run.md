[English](diagnose-a-failed-run) | **中文**

# 如何诊断失败运行

先保留运行目录和完整日志，不要立即删除证据。按“最早失败阶段”定位。

## 配置/输入阶段

症状：`Unknown parameter`、`Unknown problem_id`、ghost 不足、非法算法组合。

做法：

```

sh
pangu --check-input -i case.in
```

核对 block/key 拼写、native/translate 模式、EOS–Riemann 组合和 `nghost`。

## Mesh 建立阶段

症状：边界不成对、尺寸不可分、rank 多于块、AMR 参数错误。缩小为 Serial、均匀网格，打印 Mesh 结构；检查全局/块尺寸与周期边界。

## 第一个时间步失败

症状：NaN、负密度/压力、`dt` 无效。优先检查初值采样、单位、EOS、face B、边界和 floor；然后用 DC+LLF、较低 CFL 做诊断基线。稳健算法成功不等于原设置错误已解决。

## 演化中途失败

找到最后正常快照与第一个异常快照，比较 `time/dt/cycle/nbtotal`。检查强梯度、边界到达时间、AMR 接口、FOFC/floor 活动和源项。

## MPI/GPU/HDF5 特有

- MPI：核对编译器与启动器，先 1 rank 再 2 rank；
- GPU：确认驱动/设备暴露与架构，先最小网格；
- HDF5：确认构建启用、库 ABI、输出目录权限和存储空间；
- restart：核对网格、变量布局、文件完整性和版本。

## 报告问题时提供

PANGU/Parthenon commit、dirty 状态、构建选项、编译器、输入、完整命令、rank/GPU、日志尾部、最早异常文件及最小复现。错误文本索引见[错误信息参考](zh-error-message-reference)。
