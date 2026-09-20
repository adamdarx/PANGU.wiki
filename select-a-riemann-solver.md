**English** | [中文](zh-select-a-riemann-solver)

# Select a Riemann solver

Set `rsolver` in `<hydro>` or `<mhd>`. HLLE is a robust baseline; LLF is more dissipative; HLLC is available for non-isothermal Newtonian Hydro; Roe is available for Newtonian Hydro; HLLD is available for Newtonian MHD. Relativistic systems use LLF or HLLE. Unsupported combinations fail at initialization. See [Riemann solvers](riemann-solvers).
