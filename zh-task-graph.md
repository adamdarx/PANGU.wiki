[English](task-graph) | **中文**

# 任务图

Parthenon TaskCollection 用依赖关系表达一个 stage 中哪些操作可并行、哪些必须等待。PANGU driver 不直接写一个长串同步循环，而是为块或 partition 建立多个 region。

## 稳定 stage 的主序列

```

text
开始接收边界/通量修正
        │
        ├── 每块计算通量 ──► 可选 FOFC
        │
        ▼
多块/AMR flux correction
        ├── cell flux divergence ─► average/update cell state
        └── MHD face curl ────────► average/update face B
                                      │
                                      ▼
                                边界交换
                                      │
                                      ▼
                                源项与 derived
                                      │
                          最终 stage: dt/AMR 标记
```

不同 block 的通量计算可并行；同一 partition 的 update 必须等待通量修正。MHD cell 与 face 更新有独立分支，但在边界交换前合流。

## 数据容器

- `base`：完整时间步起点；
- `stage_name[s-1]`：当前 stage 输入；
- `stage_name[s]`：更新后状态；
- `dUdt`：cell 通量散度和 MHD face curl 的右端暂存。

low-storage integrator 的 `beta` 等系数决定 average/update 权重。

## 后续物理插入

插件贡献必须明确位于 RK exchange、通量、守恒更新和 primitive recovery 的哪个依赖点。顺序错误会让 stencil 读取陈旧 ghost，或让 face B 与 cell conserved 不同步。任务依赖属于数值算法合同。

源码导览见[Driver 与任务合同](zh-driver-and-task-contracts)。
