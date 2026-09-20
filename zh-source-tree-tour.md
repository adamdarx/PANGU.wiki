[English](source-tree-tour) | **中文**

# 源码树导览

PANGU 自有运行时代码位于 `src/`，官方插件位于 `plugins/`，正式输入位于 `input/`，测试位于 `tst/`。Parthenon 是独立子模块；PANGU 的物理实现和应用注册不应写入其中。

```

text
src/
├── main.cc                 程序入口、CLI 和 ParthenonManager
├── app/                    参数兼容、输入检查、package/problem registry
├── driver/                 MultiStageDriver、任务组装与扩展接口
├── estimator/              编译期时间步估计模型
├── geometry/               静态、动态和同步几何
├── hydro/                  Newtonian、SR、GR Hydro package
├── mhd/                    Newtonian、SR、GR MHD 与 CT
├── reconstruct/            DC、PLM、PPM、PPMC、WENO-Z 注册表与实现
├── riemann/                各物理系统的 Riemann 求解器
├── relativity/             相对论物理组装与 primitive recovery
├── z4c/                    数值相对论、约束与物质耦合
├── pgen/                   核心问题生成器和问题专用边界
├── plugin/                 插件发现、依赖检查和注册
├── pangu/plugin_api/       对插件公开的稳定接口
├── srcterms/               核心源项
├── eos/                    状态方程
└── units/                  单位系统

plugins/
├── diffusion/
├── ohmic/                  依赖 diffusion
├── viscosity/              依赖 diffusion
├── electron/
├── radiation_cooling/
└── radiation_transport/
```

每个插件以 `plugin.cmake` 声明构建信息，以 `plugin.h` 暴露描述符，以 `plugin.cc` 完成注册。插件自己的实现可以继续放在子目录中，但问题生成器保留在核心 `src/pgen/`，使同一物理问题能够组合不同插件。

## 从一次输入追踪代码

以 `problem_id=sod` 为例：

1. `src/main.cc` 解析 CLI，建立 `ParthenonManager`；
2. `src/app/parameter_compat.cc` 规范化旧参数并验证编译配置；
3. `src/app/problem_registry.cc` 查找问题定义和问题生成器；
4. `src/app/package_registry.cc` 初始化几何、流体及已启用插件的 package；
5. `src/driver/task_assembly.cc` 组合通量、源项、更新和扩展任务；
6. Parthenon 管理 Mesh、MPI、AMR、输出和 restart 生命周期。

重构与 Riemann 求解器各自只有一个注册表。新增算法时应在注册表中声明名称和能力，避免在 package、driver 和问题生成器中重复维护分支。

## 框架所有权边界

PANGU 不重新实现 Mesh、MeshBlockPack、MPI 点对点通信、AMR 树、通用输出或 restart reader。网格生命周期功能应优先使用 Parthenon API；物理通量、源项、恢复、诊断和插件组合属于 PANGU。下一步见[运行时生命周期](zh-runtime-lifecycle)。
