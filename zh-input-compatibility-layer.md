[English](input-compatibility-layer) | **中文**

# 输入兼容层

PANGU 原生使用 `<parthenon/...>`、`<hydro>`、`<mhd>` 等 block，同时提供有限 AthenaK 输入转换。兼容目标是显式映射已支持子集，不是让任意 AthenaK 输入无修改运行。

## 模式

```

ini
<pangu>
compatibility_mode = native
strict_parameters = true
```

- `native`：只接受 PANGU schema 与任意 `parthenon/*`；
- `translate`：转换旧 `<job>/<mesh>/<meshblock>/<time>`、部分问题/EOS别名；
- `.athinput` 文件还会临时把续行字符 `&` 转为 Parthenon 可接受形式。

默认 compatibility 是 `translate`，正式 PANGU 输入显式写 `native`。

## 映射例子

- `<mesh>/nx1` → `<parthenon/mesh>/nx1`；
- `<time>/cfl_number` → `hydro/cfl` 或 `mhd/cfl`；
- `dfloor/pfloor` → `density_floor/pressure_floor`；
- `reflect` → `reflecting`；
- `pgen_name=Sod` → `problem_id=sod`。

旧 `<outputN>` 目前在 translate 模式登记并跳过，不等于完整转换；PANGU 原生输出必须用 `<parthenon/outputN>`。

## 扩展规则

新增映射必须：保持数值类型；目标不存在时才复制；非法旧参数明确失败；增加正/负测试；记录无法同算法转换的选项。不要把 WENO、PPMX 等未实现算法静默替换成 PPM。

用户输入应优先迁移到 native，减少未来歧义。
