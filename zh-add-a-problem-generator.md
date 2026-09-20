[English](add-a-problem-generator) | **中文**

# 增加一个问题生成器

本指南适用于“使用现有 Hydro/MHD 方程，只增加一组初值和诊断”。若需要新演化字段或通量，应扩展/增加 package。

## 1. 定义问题名与输入

选择稳定的小写 `problem_id`，例如 `hydro_vortex`。在 `input/hydro/` 增加原生输入，包含网格、物理、时间、输出和 `<problem>` 参数。不要复用含义不同的既有 key。

## 2. 扩展 registry

在 `src/app/problem_registry.cc` 注册名字，绑定：

- `pgen::HydroProblem` 或 `pgen::MHDProblem`；
- 对应 AfterLoop；
- flux、FOFC、source；
- package initializer。

Registry 是 driver 函数选择的单一入口。未知问题错误会列出所有注册名。

## 3. 扩展 pgen 分派

在对应 `src/pgen/*_problems.cc`：

1. 给内部 `ProblemKind` 增加枚举；
2. 在 `GetProblemKind` 映射新名字；
3. 用 `GetOrAdd*` 读取参数并验证范围；
4. 在 device `par_for` 分支设置 primitive/conserved；
5. MHD 必须先在各 face 初始化 `mhd.b_face`，最好由离散 vector potential/curl 构造无散场；
6. 初始化所有 scalars、FOFC/diagnostic scratch；
7. 如需终态诊断，扩展 AfterLoop。

避免在 Kokkos lambda 中捕获 host-only StateDescriptor、MeshSize 或字符串；先提取 trivially copyable 标量。

## 4. 更新严格参数 schema

新 `<problem>` key 必须加入 `src/app/parameter_compat.cc` 的 schema，否则 `strict_parameters=true` 会拒绝。若需要旧 AthenaK 别名，显式增加转换并测试数值类型。

## 5. 测试

- `--check-input`；
- 小网格端到端运行，有限值/正性/约束；
- 对解析解做误差与至少三分辨率收敛；
- 把输入加入问题 smoke；
- 需要时 MPI/AMR/restart/GPU；
- 更新问题参考和用户教程。

不要只凭“能运行到终点”合并新问题。
