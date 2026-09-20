[English](modify-an-input-file) | **中文**

# 教程：修改一个输入文件

本教程复制 Sod 输入，把分辨率从 128 提高到 256，并把重构从 DC 改为 PLM。目标是学习受控修改，而不是盲目改变参数。

## 1. 复制正式样例

在仓库根目录执行：

```

sh
mkdir -p run-sod-plm
cp input/hydro/sod.in run-sod-plm/sod-plm.in
```

编辑 `run-sod-plm/sod-plm.in`，修改三项：

```

ini
<parthenon/mesh>
nx1 = 256

<parthenon/meshblock>
nx1 = 64

<hydro>
reconstruct = plm
```

全局网格有 256 个 cell，每个 MeshBlock 64 个 cell，因此会建立四个 block。PLM 使用受限线性重构，比 DC 在平滑区耗散更低，同时需要至少两个 ghost cell；原输入 `nghost=2` 已满足。

## 2. 在运行前校验

```

sh
build-serial/src/pangu --check-input -i run-sod-plm/sod-plm.in
```

不要跳过此步。若误写成 `recontruct`，严格参数模式会给出 `Unknown parameter <hydro>/recontruct`，而不是静默使用默认值。

## 3. 运行修改版

```

sh
cd run-sod-plm
../build-serial/src/pangu -i sod-plm.in
```

日志中的 Mesh 结构应显示四个 MeshBlock。终态 CSV 有 257 行：一行表头和 256 个 cell。

```

sh
wc -l pangu-hydro-final.csv
```

## 4. 预测并观察差异

更高分辨率和 PLM 通常会使接触面、激波和稀疏波边缘更锐利，但间断附近仍受限制器控制，不会达到平滑函数上的理想二阶精度。时间步还会变小，因为 cell 宽度减半；总 cycle 会明显增加。

## 5. 不要同时改变太多因素

进行数值比较时一次只改变一个主要因素，并保留：输入文件、PANGU/Parthenon commit、构建选项和运行命令。若同时改变分辨率、重构、Riemann、CFL 和边界，你将无法判断差异来自哪里。

## 进一步练习

- 保持 256 cells，把 `rsolver` 改为 `hllc`；
- 使用 `ppm` 时把 `nghost` 提高到至少 3；
- 将 `tlim` 改为 0.1，观察波系尚未到达原终态位置。

算法限制见[数值方法参考](zh-numerical-method-reference)。
