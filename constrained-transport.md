**English** | [中文](zh-constrained-transport)

# Constrained transport

Ideal MHD requires $\nabla\cdot\mathbf B=0$. CT stores magnetic flux on faces and electric fields on edges, then updates fluxes with a discrete curl so the discrete `div(curl)` cancels algebraically.

```text
B1: x1 faces
B2: x2 faces
B3: x3 faces
E1/E2/E3: edges in the corresponding direction
Fluid conserved and primitive variables: cell centers
```

This staggered topology is part of the algorithm.

1. The MHD Riemann solver produces fluid fluxes and transverse electric fields on each face.
2. GS07 corner-EMF reconstruction combines neighboring face and cell information into edge electric fields.
3. Each face field is updated by the circulation of the surrounding edge EMFs.
4. Cell-centered B is derived by averaging updated faces.
5. `mhd.divb` is computed from face-flux differences and cell geometry.

GLM transports and damps divergence error as an additional wave and follows a different variable layout and discrete path. It can be valid, but it does not reproduce PANGU's face-centered CT algorithm.

Shared faces must agree across blocks. Coarse–fine boundaries require compatible face prolongation/restriction and edge-EMF correction. Validation should cover MPI, dynamic AMR, and restart paths.

Monitor `mhd_max_abs_divb`, the magnitude and location of `mhd.divb`, restoration of `mhd.b_face`, peaks near AMR interfaces, and physical correctness beyond the divergence diagnostic.
