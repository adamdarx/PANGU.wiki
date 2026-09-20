**English** | [中文](zh-field-output-files)

# Field-output files

Parthenon HDF5 `.phdf` files store MeshBlocks, coordinates, refinement levels, time/cycle, component labels, and selected fields.

```ini
<parthenon/output1>
file_type = hdf5
dt = 0.01
variables = hydro.cons,hydro.prim,hydro.fofc
write_xdmf = true
```

HDF5 output requires `PANGU_ENABLE_HDF5=ON`. Verify the Variables list after a run. Unflattened arrays commonly have block, component, z, y, and x dimensions; AMR blocks cannot be reshaped into a uniform global array by block order. Face-centered `mhd.b_face` has different component extents from cell fields. Cell averaging is useful for visualization, while CT diagnostics require native topology.

Check `Time`, `NCycle`, `NumDims`, `NumBlocks`, `MaxLevel`, `MeshBlockSize`, coordinates, and Variables before comparing files. `.phdf` is analysis output; `.rhdf` retains native-precision independent state required for restart.
