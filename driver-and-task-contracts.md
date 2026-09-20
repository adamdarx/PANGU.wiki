**English** | [中文](zh-driver-and-task-contracts)

# Driver and task contracts

A task contribution declares dependencies and work at a defined stage point: flux calculation, correction, conservative update, source application, boundary exchange, primitive recovery, or final-stage diagnostics. Dependencies must prevent stale ghost reads and keep cell conserved state synchronized with face B. Extensions should compose with existing contributors and must not introduce hidden global synchronization or direct MPI messaging.
