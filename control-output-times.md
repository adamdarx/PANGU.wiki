**English** | [中文](zh-control-output-times)

# Control output times

Configure each `<parthenon/outputN>` block with its file type and either a physical-time cadence such as `dt` or an applicable cycle cadence. Use separate output blocks for lightweight history, analysis fields, and restart checkpoints. Ensure that output cost and storage fit the run, and verify internal `Time`/`NCycle` rather than relying only on filenames.
