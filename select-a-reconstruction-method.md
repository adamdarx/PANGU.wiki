**English** | [中文](zh-select-a-reconstruction-method)

# Select a reconstruction method

Set `reconstruct` in the active `<hydro>`, `<mhd>`, or plugin section. Begin with `plm`, use `dc` for a highly dissipative diagnostic baseline, and evaluate `ppm`, `ppmc`, or `wenoz` with convergence tests. The selected method must support the active physics and available ghost width. See [reconstruction](reconstruction) and the [method matrix](numerical-method-reference).
