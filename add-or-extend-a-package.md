**English** | [中文](zh-add-or-extend-a-package)

# Add or extend a package

Register parameters, fields, topology metadata, refinement operators, callbacks, and history variables in one package initializer. Public packages are added through `src/app/package_registry.cc`; problem-specific main packages are selected by the problem registry. Keep flux and source implementations in physics modules and task ordering in driver contributions. Avoid duplicate field names and duplicate ownership of the same update.
