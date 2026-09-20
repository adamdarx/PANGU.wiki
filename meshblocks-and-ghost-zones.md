**English** | [中文](zh-meshblocks-and-ghost-zones)

# MeshBlocks and ghost zones

A Mesh is the global domain; a MeshBlock is Parthenon's unit of scheduling, communication, and AMR. Each block stores interior cells surrounded by ghost zones. Blocks distribute work across MPI ranks and device kernels, exchange only boundary data, support block-based refinement, and enable load balancing.

Reconstruction near a block edge needs neighboring or physical-boundary data. Parthenon exchanges independent fields and applies boundary callbacks before PANGU flux kernels use the stencil. DC and PLM require at least two ghost cells; PPM, PPMC, and WENO-Z require at least three on their Newtonian paths. Relativistic requirements are recorded separately in the reconstruction registry.

Ghost zones are normally excluded from HDF5 output. When emitted for debugging, duplicated block boundaries and physical fill values must not be assembled as ordinary interior data. At AMR interfaces, cell-centered conserved fields, face B, and edge quantities require topology-specific restriction and prolongation.
