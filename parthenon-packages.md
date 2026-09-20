**English** | [中文](zh-parthenon-packages)

# Parthenon packages

A package is the runtime boundary through which PANGU gives Parthenon a related set of parameters, fields, metadata, callbacks, and history variables. It commonly registers EOS and numerical parameters; independent, derived, and diagnostic fields; Cell/Face, flux, ghost, restart, and refinement metadata; and callbacks such as `FillDerived`, `EstimateTimestep`, and `CheckRefinement`.

A package defines how a class of equations evolves. A problem generator defines how one concrete problem is initialized. For example, Sod and KH use the same Hydro package but select different initialization paths.

At startup PANGU adds common packages, obtains the main initializer from the problem registry, and lets Parthenon merge them into resolved state and allocate storage. New physics should expose data and standard callbacks through packages so output, restart, AMR, and boundary infrastructure understand each field.
