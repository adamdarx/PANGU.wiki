**English** | [中文](zh-coding-and-provenance)

# Coding, licensing, and provenance

PANGU uses C++20 and Kokkos. Device lambdas capture only device-copyable data; host I/O, `ParameterInput`, and `StateDescriptor` stay outside device kernels. Add sources to CMake and run formatting and source-layout audits.

Keep provenance and licenses for algorithms derived from BSD-3-Clause references such as AthenaK, AthenaPK, or KHARMA. Record the project and algorithm near the implementation and maintain LICENSE/NOTICE information. Reimplementation does not remove attribution obligations.

```bash
cmake --build build-serial --target format-check
git diff --check
python3 tst/smoke/source_layout_audit.py --root .
```
