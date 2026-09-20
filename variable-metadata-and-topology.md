**English** | [中文](zh-variable-metadata-and-topology)

# Variable metadata and topology

Metadata determines whether a field is independent or derived, cell-, face-, or edge-centered, ghost-filled, restartable, flux-carrying, sparse, or refined. These flags control allocation, communication, output, restart, and AMR behavior. Match metadata to the mathematical topology: in CT, face B cannot be replaced by a cell field, and edge EMFs require edge semantics. Document component ordering and ensure derived fields can be rebuilt from restartable independent state.
