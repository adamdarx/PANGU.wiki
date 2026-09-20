[English](reproducible-runs) | **中文**

# 可复现运行

一份可复现结果不仅需要输入文件。编译器、精度、后端、代码版本、Parthenon 版本、命令行覆盖和进程布局都会影响结果或性能。

## 每次正式运行至少记录

```

sh
git rev-parse HEAD
git status --short
git -C parthenon rev-parse HEAD
build-serial/src/pangu --pangu-version
cmake -LA -N build-serial
```

同时保存：

- 完整输入文件及其哈希；
- 完整启动命令和当前工作目录；
- MPI rank/thread/GPU 数与绑定；
- 编译器版本、CMake 选项、Release/Debug；
- 标准输出/错误日志；
- 关键输出文件名和校验哈希；
- 后处理脚本与 Python 环境。

## Dirty 工作树

`--pangu-version` 会显示 `clean` 或 `dirty`。dirty 表示配置构建时主仓库有未提交变化；即使当前 `git diff` 后来改变，二进制仍记录配置时状态。生产结果应尽量来自可识别 commit 的 clean checkout，或保存完整补丁。

## 输入与命令行

命令行覆盖不会写回原输入。把启动命令复制到日志，或在运行前生成一份最终参数清单。可用 Parthenon `-p [regex]` 打印参数并退出；PANGU `--check-input` 则验证规范化后的 package 配置。

## 浮点可复现性

不同 MPI 分解、GPU/CPU、编译器优化和规约顺序可能导致舍入级差异。科学复现通常应比较物理量、范数、守恒和约束，而不是默认要求任意硬件逐字节相同。restart 连续性等受控路径可设更严格标准。

## 目录组织建议

```

text
run-case-name/
├── input.in
├── command.txt
├── version.txt
├── run.log
├── outputs...
└── analysis/
```

不要把大输出直接提交到源码 Git；使用项目数据存储并保留哈希与元数据。
