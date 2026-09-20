**English** | [中文](zh-boundary-condition-reference)

# Boundary-condition reference

| Name | Behavior | Requirement |
|---|---|---|
| `periodic` | Connects inner and outer topology | Both sides of a direction must be periodic |
| `outflow` | Zero-gradient-style fill | Does not guarantee prevention of inflow |
| `reflecting` | Parthenon reflection | Normal vector components receive reflection parity |

The six keys are `ix1_bc`, `ox1_bc`, `ix2_bc`, `ox2_bc`, `ix3_bc`, and `ox3_bc`. Degenerate directions normally use periodic boundaries. Compatibility mode translates legacy `reflect` to canonical `reflecting`; native inputs should use canonical names.
