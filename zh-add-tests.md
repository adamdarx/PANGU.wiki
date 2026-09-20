[English](add-tests) | **中文**

# 增加测试

PANGU 测试分为数学 kernel、输入/smoke、问题回归、算法矩阵、参考比较和后端门禁。新增功能至少覆盖最低层和一个端到端层。

## C++ unit

`tst/unit/hydro_kernels.cc`、`tst/unit/mhd_kernels.cc` 检查 EOS、重构、Riemann 等纯数学。新增不依赖 Mesh 的核心公式优先在这里测试：常量保持、同态通量、有限值、解析关系和边界条件。

## 输入与负测试

使用 `--check-input` 验证合法输入；`tst/smoke/expect_failure.py` 可断言非法组合包含预期错误文本。每个新参数至少覆盖默认值、合法非默认值和关键非法范围。

## 问题回归

端到端脚本在临时目录运行可执行文件，检查退出码、`Driver completed`、输出存在、有限值、正性和约束。不要把生成文件写入源码根目录。

## 高级门禁

- 三分辨率收敛；
- Serial/MPI 分解一致；
- 动态 AMR；
- 连续/restart 等价；
- 实际 GPU；
- AthenaK/AthenaPK 公共算法多时刻比较。

## CMake 注册

使用 `add_test` 并设置有意义 labels，例如 `stageN;unit`、`regression`、`restart`。测试只有在依赖/参考可执行文件存在时才注册的条件要清晰。

## 测试质量

避免只检查文件存在；至少验证物理/数值内容。失败输出包含命令、工作目录和日志尾部，确保用户能复现。
