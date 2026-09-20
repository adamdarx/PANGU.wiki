[English](runtime-lifecycle) | **中文**

# 运行时生命周期

程序入口位于 `src/main.cc`，以 `ParthenonManager` 驱动整个生命周期。

## 启动序列

```

text
解析 --pangu-version / --check-input，并保留 Parthenon 参数
        │
ConfigureApplicationDefaults
        │
ParthenonInitEnv（CLI、Kokkos、MPI、ParameterInput）
        │
NormalizeParameters → ValidateParameters
        │
ConfigureProblem
        │
ProcessPackages
        │
ParthenonInitPackagesAndMesh
        │
Driver::Execute
        │
ParthenonFinalize
```

`--check-input` 在 ProcessPackages 后提前退出：它检查 package 参数和字段注册，但不建完整 Mesh 或执行 problem generator。

## ApplicationInput

`ConfigureApplicationDefaults` 注册 `ProcessPackages` 并启用 Parthenon 默认 reflecting boundary。`ConfigureProblem` 再根据 registry 设置 `ProblemGenerator` 与 `UserWorkAfterLoop`。

## 初始化与恢复

普通 `-i` 运行创建新 Mesh 并调用问题生成器；`-r` 从 restart 恢复独立字段、Mesh、time/cycle，不重新生成初值。package 的 derived 回调随后恢复可计算状态。

## 异常处理

PANGU 捕获标准异常，打印 `PANGU fatal error`，并在 Kokkos/MPI 已初始化时尝试正确 finalize。新代码应使用 Parthenon 的 REQUIRE/FAIL 报告上下文，避免 device kernel 中不可处理的 host 异常。

任务细节见[Driver 与任务合同](zh-driver-and-task-contracts)。
