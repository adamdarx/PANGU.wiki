**English** | [中文](zh-finite-volume-method)

# Finite-volume method

PANGU treats the conserved state in each cell as a volume average and updates it with numerical fluxes on cell faces. Neighboring cells share the same face flux, so internal outflow and inflow cancel discretely.

For $\partial_tU+\partial_xF(U)=S(U)$,

$$
\frac{dU_i}{dt}=-\frac{F_{i+1/2}-F_{i-1/2}}{\Delta x_i}+S_i.
$$

Multiple dimensions sum face contributions. General grids use face areas and cell volumes supplied by Parthenon's coordinates interface.

A stage recovers primitive variables, reconstructs face states, solves Riemann problems, applies multiblock/AMR flux correction, updates from flux divergence, applies sources and boundary exchange, and estimates the next timestep. MHD updates face-centered B separately with the curl of edge EMFs.

Conservation does not imply a constant domain integral when boundaries or source terms contribute. Overall accuracy also depends on time integration, initial sampling, boundaries, limiting, grid geometry, and solution smoothness.

See [reconstruction](reconstruction), [Riemann solvers](riemann-solvers), and [explicit integration](explicit-time-integrators).
