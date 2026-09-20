**English** | [中文](zh-command-line-reference)

# Command-line reference

```text
pangu [PANGU options] [Parthenon options] [block/key=value ...]
```

| Option | Purpose |
|---|---|
| `--pangu-version` | Print PANGU and Parthenon revision information |
| `--list-plugins` | List plugins compiled into the executable |
| `--check-input` | Normalize and validate input, initialize packages, then exit |
| `-i <file>` | Read an input file |
| `-r <file>` | Resume from restart |
| `-a <file>` | Analysis/postprocess mode |
| `-d <dir>` | Set run directory |
| `-p [regex]` | Print resolved parameters |
| `-c` | Print underlying build configuration |
| `-m <nproc>` | Print Mesh structure for a process count |
| `-t HH:MM:SS` | Internal wall-time limit |
| `-w <seconds>` | Watchdog timeout |
| `-h` | Help |

Override parsed values with `block/key=value`, for example `hydro/reconstruct=plm`. With restart, stored input is read first and explicit overrides are applied afterward.
