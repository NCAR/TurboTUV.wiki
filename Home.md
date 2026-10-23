# TurboTUV

TurboTUV is an LLM experiment by the **NCAR Agentic Coding Task Force**,
sponsored by the [Community Software Facility](https://ncarprojects.ucar.edu/csf)
and the [NCAR Office of Strategic Projects AI Initiative](https://ncarprojects.ucar.edu/ai).
In it, LLM coding agents translate NCAR's [TUV-x](https://github.com/NCAR/tuv-x)
photolysis model to C, validate the translation against the original Fortran,
and make it fast. The scientific software engineer (SSE) supervising the
project is David Fillmore.

The result is a C11 translation of TUV-x 0.17.0, with all of TUV-x's
scientific data compiled into the library. It computes the six radiation
fields (direct, downward and upward flux and irradiance), actinic flux and
spectral irradiance, and photolysis, heating and dose rates for atmospheric
columns. It reads the original TUV-x JSON and YAML configurations unchanged.

The translation was validated against the original Fortran at
double-precision roundoff on two toolchains, through 71.5 million direct
numerical comparisons per toolchain. Complete-model results are bit-identical
with GCC/GFortran and within one relative epsilon with Clang/Flang. Models run
by default in **prepared execution**. Work that cannot change between columns
is done once, when the model is built, and the remaining kernels are arranged
for the hardware. A column then runs **4.3–7.6x faster than the C baseline and
5.4–6.8x faster than the original Fortran TUV-x**, and every output is
unchanged bit for bit.

The opt-in [`reaper`](https://github.com/NCAR/TurboTUV/tree/reaper) branch now
adds **2.030x over prepared main** for TS1/GCC (95% lower bound
2.025x), under documented roundoff gates. This completes the clarified
one-case session goal; the other three cases are deferred. See [REAPER](REAPER)
for the new controls, all four results and the handoff.

## Start here

- [Getting Started](Getting-Started): build, test, run the examples, call the library
- [Architecture](Architecture): library design, source map, model pipeline, conventions
- [Scientific Components](Scientific-Components): grids, profiles, spectra, transfer solvers, O2 bands, rates
- [Configuration](Configuration): formats, sections and keys, compiled data, validation
- [Host Model API](Host-Model-API): column updates, host inputs, execution modes, threading
- [Command-Line Runner](Command-Line-Runner): the `turbotuv` program and its JSON and NetCDF output
- [Validation](Validation): how the translation was verified, and the independent review
- [Deviations from TUV-x](Deviations-from-TUV-x): where and why C differs from the Fortran
- [Prepared Execution](Prepared-Execution): the performance design and why it is exact
- [REAPER](REAPER): further opt-in optimization, the additional 2x result, numerical gates and handoff
- [Performance](Performance): measured speedups, what each optimization contributes, profiles, memory and method
- [Benchmarking](Benchmarking): the benchmark programs and how to reproduce every number
- [Development](Development): repository layout, reference builds, tests, generators
- [History](History): how the project was built, commit by commit

## Historical exact prepared-execution results

Median time per column on an Apple M5 Pro, single threaded, with speedups.
Two workloads were measured (see [Performance](Performance)):
- **varied columns**: 300 columns whose temperature, density, ozone, solar
  zenith angle and radiation scale all change, for the C baseline against
  prepared C;
- **zenith sweep**: 300 columns at increasing solar zenith angle, for the
  original Fortran TUV-x against prepared C.

| Configuration | Toolchain | Varied columns: C baseline → prepared | Zenith sweep: TUV-x → prepared C |
| --- | --- | ---: | ---: |
| tuv_5_4: 156 wavelengths, 121 levels, 109 photolysis + 28 dose rates | GNU 16.2.0 | 8091 → 1064 µs, **7.61x** | 6389 → 1038 µs, **6.15x** |
| | LLVM 23.1.3 | 5456 → 1054 µs, **5.18x** | 5580 → 1028 µs, **5.43x** |
| ts1_tsmlt: 102 wavelengths, 121 levels, 73 photolysis + 4 heating rates | GNU 16.2.0 | 5170 → 1097 µs, **4.71x** | 6551 → 1080 µs, **6.07x** |
| | LLVM 23.1.3 | 4089 → 946 µs, **4.32x** | 6242 → 923 µs, **6.76x** |

Precomputing spectral values that cannot change between columns accounts for
76–86% of the time saved. Delta-Eddington transfer in blocks of 16
wavelengths accounts for 8–10%, and the rate sums for 4–7%. See
[what each optimization contributes](Performance#speedup-by-optimization).

## Historical exact prepared-execution baseline status

The separate `reaper` checkpoint passes 51 C/Fortran tests per compiler and
30 sanitizer tests; its full validation and limitations are on [REAPER](REAPER).

- Version 0.1.0, C11 and the system math library only; optional NetCDF output
  in the runner.
- The reviewed translation is preserved as branch
  [`baseline`](https://github.com/NCAR/TurboTUV/tree/baseline) and tag
  [`v0.1.0-baseline`](https://github.com/NCAR/TurboTUV/tree/v0.1.0-baseline).
- All 39 tests pass with Homebrew GCC/GFortran 16.2.0 and Clang/Flang 23.1.3.
  The C tests also pass under the address, undefined-behavior and leak
  sanitizers, and the concurrency test under ThreadSanitizer.

The repository's own documents are the reference for each topic:
[README](https://github.com/NCAR/TurboTUV/blob/main/README.md),
[USAGE](https://github.com/NCAR/TurboTUV/blob/main/docs/USAGE.md),
[PORTING](https://github.com/NCAR/TurboTUV/blob/main/docs/PORTING.md) and
[PERFORMANCE](https://github.com/NCAR/TurboTUV/blob/main/docs/PERFORMANCE.md).
This wiki gathers them into one guide.

## Scope

TurboTUV covers TUV-x's complete column calculation:
- every grid, profile, radiator, cross-section, quantum-yield and
  spectral-weight type;
- both transfer solvers and the host-supplied radiation path;
- the O2 band corrections;
- all three rate collections.

It does not reproduce TUV-x's MPI packing, diagnostic output files,
output-writer configuration or the legacy `oldtuv` test program. Each
process or thread builds its own model, and the runner writes its own JSON or
NetCDF format.
