# Performance

Prepared execution runs a column **4.3–7.6x faster than the C baseline** and
**5.4–6.8x faster than the original Fortran TUV-x**. Every output is
unchanged, bit for bit. This page gives the measurements, how they were
made, where the time goes and what each optimization contributes.
[Prepared Execution](Prepared-Execution) explains the design, and
[Benchmarking](Benchmarking) how to reproduce every number.

## Additional REAPER result — 2026-10-23

The opt-in `reaper` branch is compared with frozen prepared `main` at
`9e149851af5bc48fc7ce64b5fbe50c6959ff2d51`, under field-specific roundoff gates.
TS1/GCC completes the clarified one-case goal; the other three cases are
reserved for follow-on sessions.

| Configuration | Compiler | Prepared main | REAPER | Paired speedup | Lower 95% |
| --- | --- | ---: | ---: | ---: | ---: |
| `tuv_5_4.json` | GCC | 1080.7 µs | 682.1 µs | **1.583x** | 1.580x |
| `tuv_5_4.json` | Clang | 1081.0 µs | 635.9 µs | **1.700x** | 1.698x |
| `ts1_tsmlt.json` | GCC | 1110.3 µs | 546.8 µs | **2.030x** | 2.025x |
| `ts1_tsmlt.json` | Clang | 965.5 µs | 513.7 µs | **1.881x** | 1.877x |

These new Apple M5/GCC 15.2/Clang 21.1.5 measurements use ten paired rounds
and every returned field, with numerical gates tied to the timed binaries.
They are separate from the older exact prepared-execution study below.
See [REAPER](REAPER) for the method, implementation, validation and immutable
evidence links. No numerical tolerance was relaxed to obtain the result.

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

At this historical exact prepared checkpoint, scalar `exp`, `pow` and `log`
calls and the O(levels²) slant-depth implementation dominate the remaining
profile. This does not establish a lower bound for alternate implementations;
[REAPER](REAPER) subsequently improves the column under explicit roundoff gates.

## Speedup by optimization

Scratch builds of the library, not part of the repository, measured what each
optimization contributes. They time every stage of a column in both execution
modes, and can switch off one optimization at a time:

| Switch | What the prepared run does instead |
| --- | --- |
| no classification | evaluates every wavelength of every spectrum with the generic kernel, so every rate term reads both factors |
| no sharing | evaluates equal spectra separately |
| all bins | recomputes every bin of a parameterized cross section |
| zero terms kept | keeps rate terms whose product is zero |
| no tiling | sums each rate over all 121 levels in one pass |
| generic Delta-Eddington | mixes the radiators, calls `tt_delta_eddington` and scales, as the generic run does |
| one lane | runs the blocked solver one wavelength at a time |

Every variant printed the same output hash as the release build, so each
switch changes only speed. The stage timers change a column's time by about
1% or less, within the run-to-run variation. The programs ran the benchmark's
varied columns in five rotating rounds of 300 columns; times are medians.
Whole-column differences below about 3% are within the variation; the stage
times are steadier. The generic times come from the current library rather
than the baseline build, so they differ slightly from the results above.

Each optimization's saving is the time it removes from its stage between the
generic and the prepared run. Where several optimizations act on one stage,
the switches divide that stage's saving among them. Time saved per column,
with each optimization's share of the total saving:

| Optimization | tuv_5_4 Clang | tuv_5_4 GCC | ts1_tsmlt Clang | ts1_tsmlt GCC |
| --- | ---: | ---: | ---: | ---: |
| Spectrum plans: constant values once per model, varying values with hoisted subexpressions | 3,540 µs (83%) | 5,983 µs (86%) | 2,342 µs (76%) | 3,226 µs (79%) |
| Parameterized cross sections: only the affected bins | 1 µs (0%) | 6 µs (0%) | 219 µs (7%) | 204 µs (5%) |
| Equal spectra evaluated once | 32 µs (1%) | 35 µs (1%) | 69 µs (2%) | 71 µs (2%) |
| Rate terms, net | 299 µs (7%) | 410 µs (6%) | 126 µs (4%) | 168 µs (4%) |
| · zero products omitted | 325 µs | 170 µs | 114 µs | 54 µs |
| · constant products precomputed | 524 µs | 617 µs | 194 µs | 255 µs |
| · term loop in place of the generic sweep | −421 µs | −388 µs | −134 µs | −146 µs |
| · 16-level tiles | −129 µs | 11 µs | −48 µs | 5 µs |
| Blocked Delta-Eddington, net | 426 µs (10%) | 567 µs (8%) | 280 µs (9%) | 374 µs (9%) |
| · mixing and scale fused, one `exp` per level, rows built in the elimination | 166 µs | 162 µs | 124 µs | 129 µs |
| · 16 wavelengths in lock step | 260 µs | 405 µs | 156 µs | 245 µs |
| O2 band cross sections once per run | 0 µs (0%) | 1 µs (0%) | 34 µs (1%) | 53 µs (1%) |
| Flux finiteness check, which makes zero omission exact | −9 µs (−0.2%) | −14 µs (−0.2%) | −6 µs (−0.2%) | −10 µs (−0.2%) |
| **Generic → prepared** | 5,321 → 1,031 µs | 8,044 → 1,054 µs | 3,985 → 923 µs | 5,174 → 1,096 µs |

Applied one after another in this order, the optimizations multiply to the
full speedup:

| Step | tuv_5_4 Clang | tuv_5_4 GCC | ts1_tsmlt Clang | ts1_tsmlt GCC |
| --- | ---: | ---: | ---: | ---: |
| Generic | 5,321 µs | 8,044 µs | 3,985 µs | 5,174 µs |
| Spectrum plans, with parameterized bins | ×2.99 | ×3.92 | ×2.80 | ×2.96 |
| Equal spectra shared | ×1.02 | ×1.02 | ×1.05 | ×1.04 |
| Rate terms | ×1.21 | ×1.26 | ×1.10 | ×1.11 |
| Blocked Delta-Eddington | ×1.42 | ×1.54 | ×1.29 | ×1.33 |
| O2 cross sections once, flux check | ×0.99 | ×0.99 | ×1.03 | ×1.04 |
| **Prepared** | 1,031 µs: **5.16x** | 1,054 µs: **7.63x** | 923 µs: **4.32x** | 1,096 µs: **4.72x** |

Prepared time per column with one optimization switched off:

| Switched off | tuv_5_4 Clang | tuv_5_4 GCC | ts1_tsmlt Clang | ts1_tsmlt GCC |
| --- | ---: | ---: | ---: | ---: |
| nothing (prepared) | 1,031 µs | 1,054 µs | 923 µs | 1,096 µs |
| constant classification | 4,404 µs (×4.27) | 6,010 µs (×5.70) | 3,321 µs (×3.60) | 4,132 µs (×3.77) |
| sharing | 1,063 µs (×1.03) | 1,105 µs (×1.05) | 992 µs (×1.07) | 1,167 µs (×1.07) |
| parameterized bins | 1,036 µs (×1.00) | 1,083 µs (×1.03) | 1,195 µs (×1.29) | 1,332 µs (×1.22) |
| zero-term omission | 1,356 µs (×1.31) | 1,237 µs (×1.17) | 1,044 µs (×1.13) | 1,148 µs (×1.05) |
| 16-level tiles | 911 µs (×0.88) | 1,070 µs (×1.02) | 879 µs (×0.95) | 1,095 µs (×1.00) |
| blocked Delta-Eddington | 1,460 µs (×1.42) | 1,679 µs (×1.59) | 1,203 µs (×1.30) | 1,467 µs (×1.34) |
| 16 lanes | 1,292 µs (×1.25) | 1,465 µs (×1.39) | 1,080 µs (×1.17) | 1,334 µs (×1.22) |

* Spectrum plans are 76–86% of the saving. Alone, they make a column 2.8–3.9
  times faster. GCC gains most because its generic spectral kernels are the
  slowest.
* Sharing interacts with the plans. Applied to the generic evaluation,
  evaluating equal spectra once would save 1.1 ms (Clang) or 1.9 ms (GCC) per
  tuv_5_4 column, because many reactions share constant quantum yields. Once
  constant values are precomputed, sharing saves only 30–70 µs. The tables
  count it after the plans.
* Rate terms save 4–7% net. Omitting zero products and precomputing constant
  products together save 0.3–0.85 ms. The term loop gives some of that back,
  because per term it is slower than the generic sweep over contiguous arrays.
  With Clang, the 16-level tiles double the rate stage (261 µs against 132 µs
  for tuv_5_4); with GCC they save 5–11 µs.
* The blocked Delta-Eddington solver saves 8–10% of the total. Fusing the
  mixing and scale, evaluating each `exp` once and building rows in the
  elimination account for 30–45% of that; running 16 wavelengths in lock step
  for the rest.
* Recomputing only the affected bins of parameterized cross sections matters
  only for ts1_tsmlt, with its 20 such spectra: 5–7%. Computing the O2 band
  cross sections once saves one call for ts1_tsmlt's second O2 reaction. The
  flux finiteness check that makes zero omission exact costs 6–14 µs.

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
- summing each rate over all levels in one pass instead of 16-level tiles.
  With Clang, columns take 5–12% less time (911 instead of 1,031 µs for
  tuv_5_4); with GCC they change by at most 2% (see
  [Speedup by optimization](#speedup-by-optimization));
- register blocking of the rate integrals across reactions;
- computing the Schumann-Runge cross sections once for both the O2 radiator
  and the O2 photolysis reaction (77 µs per column today);
- sharing parameterized-cross-section levels that fall in the same fixed
  temperature range. Most ts1 parameterizations fix T below 200–280 K;
- threads: models are independent, so a host can run one per thread, as
  `tests/test_parallel.c` does.
