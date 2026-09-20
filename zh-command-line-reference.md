[English](command-line-reference) | **中文**

# 命令行参考

基本形式：

```

text
pangu [PANGU 选项] [Parthenon 选项] [block/key=value ...]
```

## PANGU 选项

| 选项 | 作用 |
|---|---|
| `--pangu-version` | 打印框架名、版本、PANGU commit/dirty 和 Parthenon commit 后退出 |
| `--check-input` | 完成参数规范化、严格校验和 package 初始化，打印配置后退出 |

`--check-input` 通常与 `-i` 一起使用。

## Parthenon 选项

| 选项 | 作用 |
|---|---|
| `-i <file>` | 指定输入文件 |
| `-r <file>` | 从 restart 文件恢复 |
| `-a <file>` | 以 analysis/postprocess 模式读取 restart |
| `-d <directory>` | 指定运行目录 |
| `-p [regex]` | 打印匹配 block 的解析参数后退出；省略 regex 为全部 |
| `-c` | 显示底层构建配置并退出 |
| `-m <nproc>` | 输出给定进程数的 Mesh 结构后退出 |
| `-t HH:MM:SS` | 设置内部墙钟限制，结束前触发 final 输出 |
| `-w <seconds>` | 设置 watchdog timeout |
| `-h` | 打印帮助 |

## 参数覆盖

```

sh
pangu -i input/hydro/sod.in \
  parthenon/time/tlim=0.05 \
  hydro/reconstruct=plm
```

覆盖发生在输入解析后，形式必须为 `block/key=value`。它不会修改输入文件。

## Restart

```

sh
pangu -r case.out2.00010.rhdf parthenon/time/tlim=1.0
```

`-r` 不需要 `-i`；二者同时给出时，restart 内输入先读取，`-i` 文件用于更新/增加参数。

## 输入边界

生产可执行程序只解析 PANGU 原生输入。跨代码比较所需的输入转换属于测试工具职责，不进入
PANGU 的运行时接口。
