**English** | [中文](zh-add-tests)

# Add tests

Place pure mathematical checks in focused unit tests such as `tst/unit/hydro_kernels.cc` and `tst/unit/mhd_kernels.cc`. Use smoke or regression tests for package, Mesh, MPI, restart, AMR, and output behavior. Test invariants, analytic relations, convergence, failure contracts, and dependency resolution rather than duplicating implementation statements. Apply CTest labels so backend- and physics-specific subsets can be selected.
