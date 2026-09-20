[English](driver-and-task-contracts) | **中文**

# Driver 与任务合同

`PanguDriver` 继承 Parthenon `MultiStageDriver`，通过 problem registry 得到 flux、FOFC 与 source 函数，并根据是否存在 MHD package 决定是否演化 face fields。

## 每 stage 的区域

1. receive region：开始接收 boundary buffer 与 flux correction；
2. flux region：每个 MeshBlock 计算通量，随后可选 FOFC；
3. update region：应用 flux correction，计算 cell divergence；MHD 并行计算 face curl；更新并交换边界；
4. source region：应用源项；当前开发候选在最终 stage 可执行 RKL2；
5. 后续同步/轨道 region：为候选 orbital advection 保证 ghost 新鲜；
6. finish region：FillDerived，最终 stage 估计 dt 和 AMR tag。

## 函数签名合同

FluxFunction 接收 `shared_ptr<MeshBlockData<Real>>&`；StageFunction 额外接收 `dt`；face update 在 partition 级 `MeshData<Real>*` 上操作。新 registry 项必须提供与物理 package 一致的函数或明确 `nullptr`。

## 修改任务图前回答

- 任务读取/写入哪些字段和拓扑？
- 它需要最新 ghost、修正后 flux 还是 stage 末状态？
- 与 cell/face 更新是否可并行？
- 是否只在最终 stage 执行？
- 执行后是否必须再次边界交换/FillDerived？
- restart 和 AMR 是否改变顺序需求？

## 验证

任务顺序变更至少跑单块、两块、2-rank、AMR、MHD `divB`、restart 和 GPU。仅 Serial 单块成功无法证明通信依赖正确。

概念图见[任务图](zh-task-graph)。
