[English](add-or-extend-a-package) | **中文**

# 增加或扩展 Package

Package 变更会影响字段生命周期、输出、restart、AMR 和任务顺序，风险高于新增 pgen。

## StateDescriptor 最小结构

```

cpp
std::shared_ptr<parthenon::StateDescriptor>
Initialize(parthenon::ParameterInput *pin) {
  auto pkg = std::make_shared<parthenon::StateDescriptor>("my_package");
  const auto coefficient = pin->GetOrAddReal("my_package", "coefficient", 0.0);
  pkg->AddParam<parthenon::Real>("coefficient", coefficient);
  return pkg;
}
```

先验证参数范围，再 AddParam。若注册字段，明确其 topology、Independent/Derived、WithFluxes、FillGhost、Restart 和 refinement operator。

## 接入 ProcessPackages

公共 package 可在 `src/app/package_registry.cc` 加入；只属于某类问题的主演化 package 通过 problem registry initializer 选择。避免重复注册同名 package/字段。

## 回调

按需要设置：

- `FillDerivedBlock`；
- `EstimateTimestepBlock`；
- `CheckRefinementBlock`；
- history 参数；
- restart 前或问题后回调。

多个 package 的 timestep 需要正确取最小限制。derived 回调必须能够在普通更新、边界填充和 restart 后安全执行。

## 接入 driver

如果功能只是标准 package callback，不改 driver。需要新 stage 操作时，先写清数据读写与依赖，再在 TaskCollection 插入；特别注意通量修正、边界同步、MHD face update、源项与最终 timestep 的顺序。

## 测试层级

数学 kernel → package 初始化/非法参数 → 单步 → 短演化 → 多问题回归 → MPI/AMR/restart/GPU → 参考对齐。字段变更必须专门验证旧 restart 是否兼容或明确不兼容。

Metadata 详见[变量元数据与拓扑](zh-variable-metadata-and-topology)。
