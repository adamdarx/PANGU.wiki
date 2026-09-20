**English** | [中文](zh-runtime-lifecycle)

# Runtime lifecycle

Startup parses the PANGU CLI, initializes Parthenon, normalizes compatibility parameters, validates build/input contracts, resolves plugins, configures the problem registry, initializes packages, and constructs the Mesh. Each timestep executes the selected low-storage stages through the PANGU driver task graph. Finalization runs problem diagnostics, flushes output, and lets Parthenon release runtime resources. Plugin callbacks must attach to declared lifecycle points rather than bypassing package or driver ownership.
