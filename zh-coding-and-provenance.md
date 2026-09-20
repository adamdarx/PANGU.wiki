[English](coding-and-provenance) | **中文**

# 编码、许可证与来源

PANGU 是重写项目：允许复刻参考算法，但必须保持许可证、来源和框架所有权边界清晰。

## 代码归属

- PANGU 自有源码：`src/`；
- 正式输入：`input/`；
- 测试：`tst/`；
- Parthenon：子模块，通用 Mesh/MPI/AMR/输出/restart；
- AthenaK/AthenaPK/KHARMA：参考仓库，不是 PANGU 源码目录。

不得引入 AthenaK `MeshBlockPack` 或复制点对点 MPI 通信。`source_layout_audit.py` 自动检查部分禁用耦合。

## 来源注释

直接从 BSD-3-Clause 参考公式或实现推导的代码，在相关文件附近说明来源、项目和算法，例如 GS07 corner-EMF 或 MHD 波速，并同步维护 LICENSE/NOTICE 与迁移清单。重新实现不会消除来源义务。

## C++/Kokkos

- C++20；
- device lambda 只捕获可设备复制数据；
- host I/O、ParameterInput 与 StateDescriptor 不进入 device；
- kernel 名称可识别；
- 避免未定义行为和隐式窄化；
- 新源码加入 `src/CMakeLists.txt` 与 format target。

## 格式和审计

```

sh
cmake --build build-serial --target format-check
git diff --check
python3 tst/smoke/source_layout_audit.py --root .
```

开发者提交前还应运行相关测试。
