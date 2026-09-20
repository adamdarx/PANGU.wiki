**English** | [中文](zh-diagnose-a-failed-run)

# Diagnose a failed run

Start from the first error, not the final MPI cascade. Re-run `--check-input`, record the executable and plugin list, and reproduce with fewer ranks and a short time limit. Inspect the earliest nonfinite field, minimum density/pressure, timestep collapse, FOFC/floor counts, `divB`, boundaries, and AMR interfaces. Confirm that MPI, Parallel HDF5, CUDA, and architecture settings belong to the same build environment. Reduce complexity one feature at a time while preserving a failing case.
