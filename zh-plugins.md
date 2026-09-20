[English](plugins) | **中文**

# 插件总览

PANGU 把可选物理模块编译为源码插件。插件在 CMake 阶段被发现，在程序启动阶段解析依赖、能力和冲突；GPU kernel 仍是静态编译代码，不使用设备端动态库或虚函数。

## 官方插件

| 插件 | 能力 | 必需依赖 | 主要限制 |
|---|---|---|---|
| `diffusion` | 热扩散与扩散算子基础 | 无 | 当前只支持 unsplit |
| `ohmic` | Ohmic 电阻率 | `diffusion>=1.0,<2.0` | 要求 MHD |
| `viscosity` | 各向同性运动黏性 | `diffusion>=1.0,<2.0` | 要求流体 package |
| `electron` | 电子熵输运与耗散加热 | 无 | 要求相对论 MHD |
| `radiation_cooling` | 目标厚度辐射冷却 | 无 | 要求 GRMHD；与 electron、radiation transport 冲突 |
| `radiation_transport` | 辐射矩输运 | 无 | 要求 Minkowski Hydro；与 radiation cooling 冲突 |

## 启用和依赖闭包

```

ini
<plugins>
enabled = ohmic,viscosity
```

用户只写直接需要的插件。注册表会自动加入 `diffusion`，并按 `diffusion → ohmic/viscosity` 的拓扑顺序初始化。启动日志用 `requested` 与 `dependency` 区分直接请求和传递依赖。

使用以下命令查看当前可执行文件实际编入的插件：

```

bash
build/src/pangu --list-plugins
```

## 外部插件

外部插件保持为独立源码目录，通过 CMake 导入：

```

bash
cmake -S . -B build-plugin \
  -DPANGU_PLUGIN_PATHS="/path/to/plugin;/path/to/plugin-collection"
```

每个插件必须包含 `plugin.cmake`、注册类型的头文件和清单中列出的源文件。CMake 会拒绝重名、缺失依赖、版本不兼容、依赖环及 Plugin API 主版本不兼容。插件是跨平台的源码包；更换编译器、Kokkos backend、MPI 或 GPU 架构后必须重新编译。

## 冲突为何在启动前处理

两个插件如果同时拥有同一物理能量账本或同一完整 stage 图，简单叠加会造成重复更新。PANGU 因此在 Mesh 构造前拒绝已声明的冲突，不依赖初始化顺序“碰巧”覆盖另一个插件。
