[English](parthenon-packages) | **中文**

# Parthenon Package

Package 是 PANGU 把一组字段、参数和回调交给 Parthenon 的模块边界。它不是仅包含函数的命名空间，而是运行时状态描述。

## 一个 package 通常注册什么

- 参数：EOS、重构、CFL、floor、阈值等；
- 字段：independent conserved、derived primitive、diagnostic；
- metadata：Cell/Face、WithFluxes、FillGhost、Restart、refinement operator；
- 回调：FillDerived、EstimateTimestep、CheckRefinement；
- history 变量。

Hydro package 注册 `hydro.cons`、`hydro.prim` 和 `hydro.fofc`；MHD package 还注册 `mhd.b_face`、cell B、divB 与 EMF scratch。

## 问题与 package 的区别

Package 定义“怎样演化一类方程”，问题生成器定义“在给定网格上怎样初始化一个具体问题”。`problem_id=sod` 与 `problem_id=kh` 都选择 Hydro package，却调用同一个 `HydroProblem` 分派器中的不同初值路径。

## ProcessPackages

PANGU 启动时先加入 core/公共 package，再根据 `problem_id` 从 registry 获取主演化 package initializer。Parthenon 将所有 package 合并为 resolved state，建立字段存储并执行回调。

## 为什么这个边界重要

新物理应尽量通过 package 注册数据和标准回调，而不是把问题特有分支散落在 driver。这样 Parthenon 的输出、restart、AMR 和边界基础设施才能识别字段语义。

开发步骤见[增加或扩展 Package](zh-add-or-extend-a-package)。
