# History

TurboTUV was built in three stages:
1. a component-by-component translation of TUV-x 0.17.0, each component
   committed together with its Fortran comparison tests;
2. an independent review, after which the translation was preserved as the
   baseline;
3. prepared execution, which made columns several times faster without
   changing a bit of the results.

The repository began on 2026-10-16 as TurboSWLW and was renamed TurboTUV on
2026-10-18.

TurboTUV is an LLM experiment by the NCAR Agentic Coding Task Force (see
[Home](Home)). Every commit is authored under the name of the supervising
scientific software engineer. Commits from the 2026-10-19 review on also name
Claude Opus 5.5, working in Claude Code, as co-author.

## The translation — 2026-10-18

Twenty-one commits ported TUV-x from the numerical foundations up to the
complete model and the runner. Each added the Fortran comparison tests for
its part, on both toolchains:

| Commit | Step |
| --- | --- |
| [`5588074`](https://github.com/NCAR/TurboTUV/commit/5588074) | All 190 TUV-x data files compiled in. Interpolation, tridiagonal solver, spherical geometry, air mass and solar position, validated at roundoff. |
| [`9c8266d`](https://github.com/NCAR/TurboTUV/commit/9c8266d) | Delta-Eddington solver and radiator mixing |
| [`463478e`](https://github.com/NCAR/TurboTUV/commit/463478e) | The 26 cross-section kernels, with shared tables and boundary tests |
| [`5f0b1f2`](https://github.com/NCAR/TurboTUV/commit/5f0b1f2) | TUV-x's own 88-test suite made portable to both compiler sets |
| [`106dbe2`](https://github.com/NCAR/TurboTUV/commit/106dbe2) | 21 quantum yields and 13 spectral weights |
| [`6c8003a`](https://github.com/NCAR/TurboTUV/commit/6c8003a) | The four temperature parameterizations and conserving spectral preparation |
| [`ac8c6f6`](https://github.com/NCAR/TurboTUV/commit/ac8c6f6) | Photolysis, heating and dose integration, bit-identical |
| [`a169708`](https://github.com/NCAR/TurboTUV/commit/a169708) | O2 Lyman-alpha and Schumann-Runge corrections, with compiled Chebyshev coefficients |
| [`84b5221`](https://github.com/NCAR/TurboTUV/commit/84b5221) | Dense and banded LINPACK algorithms in one C implementation |
| [`96b8b39`](https://github.com/NCAR/TurboTUV/commit/96b8b39) | Discrete-ordinate eigenproblem, quadrature and Legendre helpers |
| [`6b02921`](https://github.com/NCAR/TurboTUV/commit/6b02921) | The full discrete-ordinate solver, all 16 stream counts verified |
| [`3a2dc6c`](https://github.com/NCAR/TurboTUV/commit/3a2dc6c) | Grids and profiles with embedded atmospheric and solar data |
| [`4c0afaf`](https://github.com/NCAR/TurboTUV/commit/4c0afaf) | Radiator optics; TUV-x's test input data compiled for the tests |
| [`cfe6af8`](https://github.com/NCAR/TurboTUV/commit/cfe6af8) | JSON and YAML configuration in C, checked against the Fortran configuration interface |
| [`e26c4aa`](https://github.com/NCAR/TurboTUV/commit/e26c4aa) | Prepared spectra built from the original configurations |
| [`1fd5dd5`](https://github.com/NCAR/TurboTUV/commit/1fd5dd5) | Profiles built from configuration and compiled data |
| [`5b20060`](https://github.com/NCAR/TurboTUV/commit/5b20060) | The complete model, validated against the Fortran core |
| [`f0dcd4d`](https://github.com/NCAR/TurboTUV/commit/f0dcd4d) | Host-supplied grids, profiles, radiators and radiation, and repeated column updates |
| [`c0429ff`](https://github.com/NCAR/TurboTUV/commit/c0429ff) | The `turbotuv` runner with JSON and NetCDF output, and the installable CMake package |
| [`d38ac1f`](https://github.com/NCAR/TurboTUV/commit/d38ac1f) | Independent models verified under concurrent execution |
| [`ac41e55`](https://github.com/NCAR/TurboTUV/commit/ac41e55) | The completed dual-compiler validation and data provenance audit recorded |

At this point all 37 tests then in the suite, and TUV-x's 88 tests, passed
on both toolchains. That included 71,501,781 direct comparisons per
toolchain, with complete-model results bit-identical under GCC/GFortran. The
review added the locale test, and prepared execution its own test, which
brought the suite to 39.

## Review and baseline — 2026-10-19

| Commit | Step |
| --- | --- |
| [`3721894`](https://github.com/NCAR/TurboTUV/commit/3721894) | Corrections from an independent review: the aerosol default, O3 sample extension, TUV-x's key validation, locale-independent numbers, profile and data checks, runner file modes ([details](Validation#the-independent-review)) |
| [`3376e9d`](https://github.com/NCAR/TurboTUV/commit/3376e9d) | The column benchmark `turbotuv_bench`. **This commit is the baseline**: branch `baseline`, tag `v0.1.0-baseline`. |
| [`51e6372`](https://github.com/NCAR/TurboTUV/commit/51e6372) | O3 JPL06 file entries validated as TUV-x validates them |

## Prepared execution — 2026-10-19

| Commit | Step |
| --- | --- |
| [`f065626`](https://github.com/NCAR/TurboTUV/commit/f065626) | Prepared execution: spectrum plans, rate terms and blocked Delta-Eddington, adapted from TurboMICM's design. Bit-identical to the baseline, 4.3–7.6x faster. Generic execution kept and selectable. `tools/bench_compare.py` added. |
| [`3f6a738`](https://github.com/NCAR/TurboTUV/commit/3f6a738) | `bench/tuvx_bench.F90`: the original TUV-x through the same column sweep. Prepared C is 5.4–6.8x faster than the Fortran and, with the GNU compilers, bit-identical to it. |
| [`4dfc629`](https://github.com/NCAR/TurboTUV/commit/4dfc629) | The contribution of each optimization, measured by switching each off in scratch builds: spectrum plans 76–86% of the time saved, blocked Delta-Eddington 8–10%, rate terms 4–7%. The 16-level tiles of the rate sums were found to slow Clang by 5–12%. |

The goal for this stage was a 2x speedup, with every result kept
bit-identical. Profiling showed that most of a column's time went to spectral
values that cannot change between columns, and the speedup reached
4.3–7.6x. See
[Prepared Execution](Prepared-Execution) and [Performance](Performance).

## Documentation

This wiki was written on 2026-10-19, from the repository's `README.md`,
`docs/USAGE.md`, `docs/PORTING.md` and `docs/PERFORMANCE.md`, and from the
source. Its validation counts and examples were checked against both
toolchains at commit `3f6a738`. The breakdown by optimization was added the
same day, with commit `4dfc629`.

## REAPER — 2026-10-22 to 2026-10-23

The `reaper` branch completes R0–R6 and spectral follow-ups, with generated
C rate kernels, guarded spectral math/reuse, ordered transfer improvements,
artifact lifecycle and deployment validation. Phases were committed and pushed
separately. Final checkpoint [`31faffa`](https://github.com/NCAR/TurboTUV/commit/31faffaac395b4e6658eab6e378522b19efd234d)
achieves **2.030x** on TS1/GCC against frozen prepared `main`, with a
**2.025x** 95% lower bound. The user clarified that one primary case above
2x completes this session; remaining cases are deferred. [REAPER](REAPER)
records all four results, the numerical contract, reproducible evidence and
handoff. The exact prepared/generic modes remain available and unchanged.
