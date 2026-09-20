**English** | [中文](zh-input-compatibility-layer)

# Input compatibility layer

`src/app/parameter_compat.cc` maps supported legacy blocks and keys into the canonical schema before validation. Compatibility code must be explicit, deterministic, and warn or fail on ambiguity. New code reads only canonical parameters. Keep aliases long enough for documented migration, test both canonical and legacy forms, and never silently reinterpret a value with different physical meaning.
