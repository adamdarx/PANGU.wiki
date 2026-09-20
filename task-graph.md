**English** | [中文](zh-task-graph)

# Task graph

Parthenon's TaskCollection expresses which stage operations may run concurrently and which must wait. PANGU builds regions for blocks or partitions instead of one globally synchronized loop.

```text
start boundary/flux-correction receives
        ├── block fluxes ──► optional FOFC
        ▼
multiblock/AMR flux correction
        ├── cell divergence ─► average/update cell state
        └── MHD face curl ───► average/update face B
                                      ▼
                               boundary exchange
                                      ▼
                               sources and derived
                                      ▼
                         final stage: dt and AMR tags
```

`base` is the full-step starting state, stage containers hold current and updated states, and `dUdt` stores cell divergence and the MHD face-curl right-hand side. Low-storage coefficients such as `beta` control averaging and update weights.

A plugin contribution must identify its exact dependency point relative to RK exchange, flux calculation, conservative update, and primitive recovery. Incorrect ordering can read stale ghost data or desynchronize face B and cell conserved variables; task dependencies are part of the numerical contract.
