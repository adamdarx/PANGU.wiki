[English](faq) | **中文**

# 常见问题

## 我应该从哪个输入开始？

Hydro 从 `input/hydro/sod.in`，MHD 从 `input/mhd/brio_wu.in`。先用 `--check-input`，再在独立 `run-*` 目录运行。

## 为什么最小构建要显式关闭 MPI/HDF5？

两项默认开启。没有对应依赖的机器若不设 `OFF`，CMake 会在可选库查找阶段失败。

## 为什么运行只有 `.hst`，没有 `.phdf`？

输入可能只配置 `file_type=hst`，或构建关闭 HDF5。Sod 正式输入只写 history 和问题终态 CSV。

## `--check-input` PASS 是否说明模拟一定正确？

否。它验证解析、schema、局部参数约束和 package 初始化，不建完整 Mesh、不检查初值物理合理性，也不推进时间。

## `ppm` 和 `ppmc` 是同一个方法吗？

不是。`ppm/ppm4` 对应 AthenaK PPM4，`ppmc` 对应 AthenaPK 风格重构。二者都至少需要 3 ghost。

## 为什么 isothermal + HLLC 失败？

PANGU 的 HLLC 是 ideal 能量方程路径；等温系统没有该独立能量/接触结构，程序明确拒绝组合。选择 LLF、HLLE 或 Roe。

## MHD 为什么同时有 face B 和 cell B？

`mhd.b_face` 是 CT 独立状态；`mhd.b_cell` 是从 face 平均的 derived 量，用于 primitive/输出。restart 必须保存 face B。

## `divB` 很小是否证明 MHD 正确？

只证明离散无散约束表现良好。仍需检查波结构、守恒、正性、收敛和参考解。

## MPI 运行为什么产生 rank 后缀 CSV？

问题 AfterLoop 的轻量 CSV 可按 rank 写出，避免冲突。并行通用分析应使用 `.phdf`，它保留 block/层级元数据。

## 可以直接使用 `input/relativity` 或 `input/radiation` 吗？

可以，但 executable 必须采用匹配的 PHYSICS/METRIC/MODE，输入还必须启用所需插件。先运行 `--check-input`。旧 `input/diffusion` 已删除；diffusion、Ohmic 和 viscosity 通过插件参数启用。

## 如何确认二进制版本？

```

sh
pangu --pangu-version
```

记录 PANGU commit、dirty 与 Parthenon commit。

## 如何报告 bug？

提供最小输入、完整命令、版本、构建选项、编译器、rank/GPU、完整日志和最早异常输出；不要只发终态截图。
