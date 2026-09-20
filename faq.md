**English** | [中文](zh-faq)

# FAQ

**Where should I start?** Use `input/hydro/sod.in` for Hydro or `input/mhd/brio_wu.in` for MHD, run `--check-input`, then work in a separate run directory.

**Why disable MPI/HDF5 in a minimal build?** Both default to ON and CMake must otherwise find their dependencies.

**Does `--check-input` prove physical correctness?** No. It validates parsing, schema, local constraints, and package initialization; it does not evolve a Mesh.

**Are PPM and PPMC the same?** No. `ppm`/`ppm4` and `ppmc` select distinct implementations.

**Why does isothermal HLLC fail?** The implemented HLLC path requires the ideal-gas energy equation. Use LLF, HLLE, or Roe.

**Why are both face B and cell B present?** `mhd.b_face` is the independent CT state; `mhd.b_cell` is derived for recovery and output.

**Does small `divB` prove an MHD result is correct?** No. Also check wave structure, conservation, positivity, convergence, and references.

**How do I report a bug?** Include a minimal input, full command, versions, CMake options, compiler, rank/GPU count, complete log, and earliest abnormal output.
