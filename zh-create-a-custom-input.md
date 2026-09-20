[English](create-a-custom-input) | **中文**

# 如何创建自定义输入

## 1. 选择最近的样例

不要从空文件开始。按方程与几何选择：一维 Hydro 用 Sod/linear wave，二维 Hydro 用 blast/KH，MHD 用 Brio–Wu/field loop。

```

sh
mkdir -p run-my-wave
cp input/hydro/linear_wave.in run-my-wave/my-wave.in
```

## 2. 按层修改

依次修改并每层校验：

1. `problem_id` 与 `<problem>`；
2. Mesh 范围、维度、分辨率与边界；
3. EOS 和物理参数；
4. 重构、Riemann、CFL、floor；
5. `tlim/nlim`；
6. 输出。

## 3. 严格校验

```

sh
build-serial/src/pangu --check-input -i run-my-wave/my-wave.in
```

保持 `strict_parameters=true`。校验通过不证明物理合理，只证明参数可解析并满足 package 局部约束。

## 4. 粗网格短运行

先用命令行覆盖较小网格和短 `tlim`，确认初值、边界、正性和输出。随后逐步恢复正式配置。

## 5. 建立基线

保存最终输入、版本、命令和一份小型输出；使用至少三个分辨率做收敛或与已知解/参考实现比较。

参数查阅：[输入参数参考](zh-input-parameter-reference)与[问题生成器参考](zh-problem-generator-reference)。
