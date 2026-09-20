**English** | [中文](zh-reproducible-runs)

# Reproducible operation

A reproducible result requires more than just input files. Compiler, precision, backend, code version, Parthenon version, command line overrides, and process layout can all affect results or performance.

## Record at least every official run

```sh
git rev-parse HEAD
git status --short
git -C parthenon rev-parse HEAD
build-serial/src/pangu --pangu-version
cmake -LA -N build-serial
```

Also save:

- Complete input file and its hash;
- Complete startup command and current working directory;
- MPI rank/thread/GPU number and binding;
- Compiler version, CMake option, Release/Debug;
- Standard output/error log;
- Key output file name and check hash;
- Post-processing scripts and Python environment.

## Dirty working tree

`--pangu-version` will display `clean` or `dirty`. dirty means that there are uncommitted changes in the main repository when the configuration is built; even if the current `git diff` is later changed, the binary still records the configuration state. Production results should try to come from clean checkouts that recognize commits, or save complete patches.

## Input and command line

Command line overrides do not write back the original input. Copy the startup command to the log, or generate a final parameter list before running. You can use Parthenon `-p [regex]` to print parameters and exit; PANGU `--check-input` to verify the standardized package configuration.

## Floating point reproducibility

Different MPI decompositions, GPU/CPUs, compiler optimizations, and reduction orders may result in differences in rounding levels. Scientific reproductions should generally compare physical quantities, norms, conservations, and constraints, rather than defaulting to requiring arbitrary hardware to be identical byte-for-byte. Controlled paths such as restart continuity can set stricter standards.

## Directory organization suggestions

```text
run-case-name/
├── input.in
├── command.txt
├── version.txt
├── run.log
├── outputs...
└── analysis/
```

Don't commit large output directly to source Git; use project data storage and preserve hashes and metadata.
