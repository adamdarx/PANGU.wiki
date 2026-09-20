**English** | [中文](zh-change-boundary-conditions)

# Change boundary conditions

Set each Mesh boundary to a supported Parthenon boundary or to a problem-specific user boundary. Periodic boundaries must be paired consistently. Reflecting boundaries reverse the normal component while preserving the required scalar and tangential parity; outflow boundaries must not accidentally inject matter. After changing boundaries, run a short problem that checks ghost fills, conservation budgets, corner behavior, and MPI block interfaces.
