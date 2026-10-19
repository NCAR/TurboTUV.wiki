# Performance

Prepared execution runs a column **4.3–7.6x faster than the C baseline** and
**5.4–6.8x faster than the original Fortran TUV-x**. Every output is
unchanged, bit for bit. This page gives the measurements, how they were
made, and where the time goes. [Prepared Execution](Prepared-Execution)
explains the design, and [Benchmarking](Benchmarking) how to reproduce every
number.

## Against the C baseline

`turbotuv_bench` built one model and evaluated 300 columns. Each column
changed the following through the host-update API, so no column-dependent
work could be reused:
- temperature: an offset of ±10 K plus a wave of up to 8 K;
- air and O2 profiles: ±5%;
- O3 profile: ±30%;
- solar zenith angle: 0–95°;
- radiation scale: ±1.7%.

The baseline is branch `baseline` (tag `v0.1.0-baseline`): the reviewed
direct translation. Median time per column over five rotating rounds, with
the range:

| Configuration | Compiler | Baseline | Prepared | Speedup |
| --- | --- | ---: | ---: | ---: |
| tuv_5_4: 156 wavelengths, 121 levels, 109 photolysis + 28 dose | Clang 23.1.3 | 5456 µs (5426–5554) | 1054 µs (1048–1059) | **5.18x** |
| | GCC 16.2.0 | 8091 µs (8076–8097) | 1064 µs (1056–1071) | **7.61x** |
| ts1_tsmlt: 102 wavelengths, 121 levels, 73 photolysis + 4 heating | Clang 23.1.3 | 4089 µs (4068–4123) | 946 µs (945–966) | **4.32x** |
| | GCC 16.2.0 | 5170 µs (5162–5233) | 1097 µs (1090–1106) | **4.71x** |

Within each compiler, the baseline and prepared programs printed the same hash
of every radiation field and rate of every column: the results are
bit-identical. The prepared code also removes most of the difference between
the compilers. For tuv_5_4, GCC's baseline took 48% longer than Clang's;
their prepared times differ by 1%.

## Against the original TUV-x

`bench/tuvx_bench.F90` drives the original TUV-x core through a column sweep,
and `turbotuv_bench --sweep` runs the same sweep in C. One model runs 300
columns at solar zenith angles 89·c/300 degrees with unit radiation scale, and
only the runs are timed. Both programs hash the six radiation fields and all
rates in the same order and memory layout. Median time per column, with
speedups over TUV-x built by the same compiler family:

| Configuration | Program | GNU (GFortran / GCC 16.2.0) | LLVM (Flang / Clang 23.1.3) |
| --- | --- | ---: | ---: |
| tuv_5_4 | TUV-x | 6389 µs (6372–6793) | 5580 µs (5552–5598) |
| | C generic | 8076 µs, 0.79x | 5311 µs, 1.05x |
| | C prepared | 1038 µs, **6.15x** | 1028 µs, **5.43x** |
| ts1_tsmlt | TUV-x | 6551 µs (6526–6933) | 6242 µs (6172–6549) |
| | C generic | 5112 µs, 1.28x | 3967 µs, 1.57x |
| | C prepared | 1080 µs, **6.07x** | 923 µs, **6.76x** |

With the GNU compilers, all three programs printed the same hash for each
configuration. The prepared C results equal the original TUV-x's bit for bit,
for every radiation field and rate of all 300 columns. Flang's results differ
from Clang's at roundoff, within the one relative ε recorded in
[Validation](Validation). The two C paths agree with each other exactly.

The generic C path is not uniformly faster than the Fortran. It avoids
TUV-x's copies, transposes and reallocations, but performs the same
evaluations, and GCC compiles the generic tuv_5_4 kernels less well than
GFortran does.

### The redundant work is TUV-x's design

TUV-x evaluates every calculator on demand, so it repeats column-independent
work on every run. The C generic path reproduces those evaluations on
purpose, because the port was validated against TUV-x bit for bit. In TUV-x
0.17.0:

- `photolysis_rates.F90` (`get`) calls `calculate` for every reaction's cross
  section and quantum yield on every run. Each call produces a full height ×
  wavelength array. It then forms `transpose(cross_section * quantum_yield)`
  and takes one dot product per level.
- The base cross section (`cross_section.F90`, `calculate`) and quantum yield
  (`quantum_yield.F90`, `run`) copy their one column-independent wavelength
  table into every height level. They apply overrides level by level and
  transpose into a second new array.
- `grid_warehouse%get_grid` and `profile_warehouse%get_profile` return newly
  allocated copies (`allocate(grid, source = ...)`), and every `calculate`
  call makes them.
- Temperature-parameterized cross sections (`temperature_based.F90`)
  recompute `(λ - λ0)**lp` for every term at every height level. They grow
  the spectrum through four `add_point` reallocations and re-interpolate all
  wavelength bins, including those temperature cannot affect.
- Delta-Eddington transfer calls the O(layers) `slant_optical_depth` for
  every layer of every wavelength. It evaluates `exp(-τ_slant)` at both ends
  of each layer and again for the outputs.

## Where the time goes

**Baseline.** Sampled profiles showed that transfer was not the main cost:

| | tuv_5_4 | ts1_tsmlt |
| --- | --- | --- |
| cross sections and quantum yields | about 78% | |
| temperature-parameterized cross sections | | 42% (20 spectra) |
| Delta-Eddington transfer and slant paths | 8.5% | |
| rate integrals | 6.5% | |
| spectral values that vary between columns | 5.7% | 8.2% |
| reactions with entirely constant spectra | 61 of 109 | 30 of 73 |

**Prepared.** Per stage, instrumented, Clang:

| Stage | tuv_5_4 | ts1_tsmlt |
| --- | ---: | ---: |
| Delta-Eddington transfer and mixing | 409 µs | 283 µs |
| varying reaction spectra | 250 µs | 442 µs |
| rate integrals | 263 µs | 103 µs |
| O2 band optics (radiator and reactions) | 77 µs | 77 µs |
| geometry, gas optics, actinic flux | 38 µs | 29 µs |

The prepared path is now bound by scalar `exp`, `pow` and `log` calls, which
cannot be removed without changing results. It is also bound by work that is
inherently O(levels²): the slant optical depths of the spherical geometry.

## Throughput on several cores

Models are independent, so a host runs one per thread or process. With six
benchmark processes running at once (Clang, tuv_5_4), each took about 5,800 µs
per column generic and about 1,200 µs prepared: 4.8–4.9x, close to the
single-process speedup. Each column took 7–16% longer than with one process
alone.

## Memory and construction

| | tuv_5_4 | ts1_tsmlt |
| --- | ---: | ---: |
| Peak memory of the benchmark, baseline → prepared | 12.5 → 17.1 MB | 10.5 → 13.6 MB |
| Model construction, baseline → prepared | 13.0 → 16.5 ms | 13.0 → 14.8 ms |

The extra memory is mostly the per-run rows of the varying spectra. The extra
construction time is paid once per model and is less than one column's
saving.

## Method

- **Machine.** Apple M5 Pro (6 performance and 12 efficiency cores), macOS
  26.7.1, idle, on AC power. Single threaded unless stated.
- **Builds.** CMake Release (`-O3 -DNDEBUG`) with `-ffp-contract=off` and no
  fast math, with Homebrew GCC 16.2.0 and LLVM Clang 23.1.3. The Fortran is
  TUV-x's own CMake Release build (`-O3`) with GFortran 16.2.0 or Flang
  23.1.3. As `tools/reference.py` builds it for validation, it also uses
  `-ffp-contract=off`.
- **Timing.**
  - Each program starts with one untimed column. `turbotuv_bench` then times
    each column's profile updates and run with
    `clock_gettime(CLOCK_MONOTONIC)`; with `--sweep` there are no updates.
    `tuvx_bench` times each `core%run` with `system_clock`.
  - `tools/bench_compare.py` runs every program on every configuration in five
    rounds, starting each round with a different program, and reports the
    median and range.
- **Correctness.** Each run prints an FNV-1a hash of every output value.
  `bench_compare.py` fails if programs built with the same compiler disagree,
  except those named with `--allow-differences`, such as a Flang build.
- **Instrumented profile.** The per-stage times come from `clock_gettime`
  around each stage, in a scratch copy of `model_plan.c`; they are not in
  the library.

## Further opportunities

None of these is needed for the present speedups; all are measured or
measurable:
- register blocking of the rate integrals across reactions;
- computing the Schumann-Runge cross sections once for both the O2 radiator
  and the O2 photolysis reaction (77 µs per column today);
- sharing parameterized-cross-section levels that fall in the same fixed
  temperature range. Most ts1 parameterizations fix T below 200–280 K;
- threads: models are independent, so a host can run one per thread, as
  `tests/test_parallel.c` does.
