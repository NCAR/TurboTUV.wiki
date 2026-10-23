# Benchmarking

Three programs measure TurboTUV and check that its results do not change:

| Program | Source | Built |
| --- | --- | --- |
| `turbotuv_bench` | `bench/turbotuv_bench.c` | by default (`TURBOTUV_BUILD_BENCHMARK=ON`), not installed |
| `tuvx_bench` | `bench/tuvx_bench.F90` | in a reference build (`TURBOTUV_REFERENCE_BUILD`), as `tests/tuvx_bench` |
| `bench_compare.py` | `tools/bench_compare.py` | Python 3, no other packages |

For the opt-in `reaper` branch, hash differences require full-value numerical
gates tied to the exact binaries. Its `tools/reaper/compare.py` and gated
`bench_compare.py` retain every sample and report a 95% lower paired speedup
bound. See [REAPER](REAPER#final-whole-column-measurements) for the new method
and source-pinned reproduction commands; the examples below describe the
historical exact/hash comparison.

## turbotuv_bench

```text
Usage: turbotuv_bench CONFIG [--columns N] [--repeat R] [--seed S] [--output FILE]
                      [--generic] [--sweep]
```

The benchmark builds one model and evaluates `--columns` columns (default
1000), as a host model would. Before each column it changes the following
through the host-update API, so that no column-dependent work can be reused:
- the temperature profile: an offset of ±10 K plus a sine wave of up to 8 K
  in height;
- the air and O2 profiles, scaled together by 0.95–1.05, including the
  column above the top;
- the O3 profile, scaled by 0.7–1.3;
- the solar zenith angle, 0–95°;
- the radiation scale, 0.983–1.017.

The column states come from a fixed linear congruential generator, so they
are the same on every platform. The benchmark is compiled with
`-ffp-contract=off`, so that every compiler generates the same inputs.

| Option | Effect |
| --- | --- |
| `--columns N` | columns per pass (default 1000) |
| `--repeat R` | time R passes over the same columns; only the first is hashed |
| `--seed S` | another set of column states (default 2026) |
| `--output FILE` | also write every output value of the first pass, as raw doubles |
| `--generic` | use generic execution |
| `--sweep` | hold the profiles fixed and run column c at zenith 89·c/N° with unit scale, timing only the runs and hashing what TUV-x also returns |

It runs one untimed column first, then prints two lines:

```text
config=examples/ts1_tsmlt.json columns=100 levels=121 wavelengths=102 photolysis=73 heating=4 dose=0 execution=prepared
elapsed_ms=92.931 per_column_us=929.31 hash=1832430c9a680906
```

`hash` is a 64-bit FNV-1a hash of the bytes of every output of every column:
- the six radiation fields;
- the actinic flux and spectral irradiance, except in a sweep;
- the photolysis, heating and dose rates.

Equal hashes from two builds or modes mean bit-identical results. If the
model could not be prepared, the execution reads `generic (not prepared)`.

## tuvx_bench

```text
tuvx_bench CONFIG [--columns N] [--repeat R]
```

`tuvx_bench` runs the original TUV-x core through the column sweep of
`turbotuv_bench --sweep`. One TUV-x model runs column c at zenith 89·c/N°
with unit scale; only `core%run` is timed, after one untimed column. It hashes
the radiation fields and the photolysis, heating and dose rates, in the same
order and memory layout as `turbotuv_bench --sweep`. Equal hashes therefore
mean that the C and the Fortran results are bit-identical.

TUV-x opens its data files by relative paths. Run `tuvx_bench` from the
reference build's runtime directory, `build/<dir>/tests/reference-runtime`,
which links TUV-x's `data/` and `test/` directories.

## bench_compare.py

```text
bench_compare.py NAME=PATH[:ARG,ARG] ... --config FILE [--config FILE ...]
                 [--columns 300] [--rounds 5] [--csv FILE]
                 [--allow-differences NAME ...]
```

- **Programs.** Each `NAME=PATH[:ARGS]` names a benchmark program and its
  extra arguments (comma separated).
- **Rounds.** Every round runs every program on every configuration. Each
  round starts with a different program, so drift on the machine does not
  favor one program.
- **Report.** The median time per column, its range, and the speedup over
  the first program of the same group.
- **Groups.** Programs whose names share the suffix after the last `-`, such
  as `baseline-llvm` and `prepared-llvm`, were built with the same compiler.
  They must print the same hash, or the script fails.
- **Exceptions.** Programs named with `--allow-differences` are compared and
  reported as `(differs)` instead of failing. Use this for a Fortran build
  whose results differ at roundoff, such as Flang.
- **CSV.** `--csv` writes every individual timing.

For example, generic against prepared execution in one build:

```text
$ python3 tools/bench_compare.py generic-llvm=build/c-llvm/turbotuv_bench:--generic \
      prepared-llvm=build/c-llvm/turbotuv_bench \
      --config examples/tuv_5_4.json --config examples/ts1_tsmlt.json --columns 100 --rounds 3
3 rounds, 100 columns per run; median per column (range)

tuv_5_4
  generic-llvm          5296.0 us (5289.8-5308.6)   1.00x  hash 24933d987272514e
  prepared-llvm         1032.6 us (1028.9-1035.0)   5.13x  hash 24933d987272514e

ts1_tsmlt
  generic-llvm          3962.2 us (3948.4-3991.2)   1.00x  hash 1832430c9a680906
  prepared-llvm          924.0 us (922.3-925.9)   4.29x  hash 1832430c9a680906
```

## Reproducing the published numbers

Use an idle machine on AC power.

**Baseline against prepared** ([Performance](Performance#against-the-c-baseline)).
Build the preserved baseline in a worktree, then compare. The published
numbers used Homebrew's LLVM Clang 23.1.3, not Apple's `clang`. Repeat with
`CC=gcc-16` for the GNU rows.

```sh
CC=$(brew --prefix llvm)/bin/clang
git worktree add ../TurboTUV-baseline baseline
cmake -S ../TurboTUV-baseline -B ../TurboTUV-baseline/build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_COMPILER=$CC
cmake --build ../TurboTUV-baseline/build -j
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=$CC
cmake --build build/release -j
python3 tools/bench_compare.py baseline-llvm=../TurboTUV-baseline/build/turbotuv_bench \
    prepared-llvm=build/release/turbotuv_bench \
    --config examples/tuv_5_4.json --config examples/ts1_tsmlt.json --rounds 5
```

`turbotuv_bench --generic` in the current build runs the same generic code as
the baseline. Its hash equals the baseline's, so it is a quick check without a
second build.

**Against the original TUV-x** ([Performance](Performance#against-the-original-tuv-x)).
This needs reference builds for both toolchains; see
[Development](Development#reference-builds). Here they are configured in
`build/c-gcc` and `build/c-llvm`. Run from the GNU reference runtime
directory, where TUV-x's relative data paths resolve:

```sh
cd build/c-gcc/tests/reference-runtime
python3 ../../../../tools/bench_compare.py \
    tuvx-gnu=../tuvx_bench generic-gnu=../../turbotuv_bench:--sweep,--generic \
    prepared-gnu=../../turbotuv_bench:--sweep \
    tuvx-llvm=../../../c-llvm/tests/tuvx_bench \
    generic-llvm=../../../c-llvm/turbotuv_bench:--sweep,--generic \
    prepared-llvm=../../../c-llvm/turbotuv_bench:--sweep \
    --config ../../../../examples/tuv_5_4.json \
    --config ../../../../examples/ts1_tsmlt.json \
    --columns 300 --rounds 5 --allow-differences tuvx-llvm
```

With the GNU compilers, `tuvx-gnu`, `generic-gnu` and `prepared-gnu` print the
same hash: TurboTUV reproduces TUV-x bit for bit. `tuvx-llvm` is reported as
differing at roundoff.

## Measuring each optimization

The [breakdown by optimization](Performance#speedup-by-optimization) comes
from scratch builds, which are not part of the repository.
- **Builds.** They reuse the objects of the two reference builds
  (`build/c-gcc` and `build/c-llvm`) and recompile only the files involved:
  `model_run.c`, `model_plan.c`, `spectrum_plan.c` and `radiation_block.c`,
  and a copy of the benchmark.
- **Stage timers.** A timer (`mach_absolute_time`) around each stage of a
  column accumulates over the timed columns, in both execution modes. The
  benchmark copy prints each stage's time per column. The stages are:
  - geometry and radiator cross sections;
  - O2 radiator optics, mixing, the solver and scaling;
  - actinic flux and irradiance;
  - reaction spectra, O2 reaction cross sections and rates.
- **Switches.** One preprocessor macro switches off each optimization. The
  Performance page lists what each switch does instead.
- **Check.** Every variant must print the release build's hash for every
  configuration. A switch that changed a result would be a bug in the switch.
  - The check caught one. Zeroing the constant values let spectra that
    differ only in their band overrides compare equal and be shared.
  - Plans compare equal only when their constant values match, so the
    corrected switch computes the constants as usual.
- **Timing.** Each compiler ran eleven programs: the release benchmark and
  the instrumented build, each in both modes, and the seven switches. They
  ran on both configurations in five rotating rounds of 300 columns.
- **Attribution.** An optimization's saving is the time it removes from its
  stage between the generic and the prepared run. Where several act on one
  stage, the switches divide its saving among them.
- **Overhead.** The timers change a column's time by about 1% or less.

## Memory

Peak memory is the maximum resident set size that `/usr/bin/time -l` reports
on macOS for `turbotuv_bench CONFIG --columns 300`.
