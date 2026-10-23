# REAPER

The 2026-10-23 session achieved an additional **2.030x speedup** for
`ts1_tsmlt.json` with GCC, with a **2.025x 95% lower confidence bound**.
The denominator is prepared `main` at
[`9e14985`](https://github.com/NCAR/TurboTUV/commit/9e149851af5bc48fc7ce64b5fbe50c6959ff2d51),
not the older generic baseline or the Fortran zenith sweep. The user clarified
that one passing primary case completes this session. Optimization of the other
three cases is reserved for follow-on sessions; no impossibility claim is made.

Implementation: branch [`reaper`](https://github.com/NCAR/TurboTUV/tree/reaper),
checkpoint [`31faffa`](https://github.com/NCAR/TurboTUV/commit/31faffaac395b4e6658eab6e378522b19efd234d).
The exact prepared default and generic control retain their existing contracts.
The new mode is opt-in and permits explicitly gated binary64 roundoff.

## Final whole-column measurements

| Configuration | Compiler | Prepared main | REAPER | Paired speedup | Lower 95% |
| --- | --- | ---: | ---: | ---: | ---: |
| `tuv_5_4.json` | GCC | 1080.7 µs | 682.1 µs | **1.583x** | 1.580x |
| `tuv_5_4.json` | Clang | 1081.0 µs | 635.9 µs | **1.700x** | 1.698x |
| `ts1_tsmlt.json` | GCC | 1110.3 µs | 546.8 µs | **2.030x** | 2.025x |
| `ts1_tsmlt.json` | Clang | 965.5 µs | 513.7 µs | **1.881x** | 1.877x |

Apple M5 ARM64/macOS, GCC/GFortran 15.2.0 and Clang/Flang 21.1.5; Release
`-O3 -DNDEBUG -ffp-contract=off`, using the macOS 26.5 SDK. Each compiler is
compared with its own frozen-main build on the same machine. These are new
controls, separate from the older M5 Pro/compiler measurements on [Performance](Performance).

All four cases use one thread, the existing single-column host API, and every
returned radiation field and rate. Temperature shape and offset, air, O2, O3,
zenith and scale change across 300 columns. Ten rotating paired rounds repeat
each set ten times: 80 samples, all longer than one second, with no discarded
outliers. The table reports paired median ratios and one-sided 95% bootstrap
lower bounds from independent rounds, not ratios multiplied across optimizations.
Setup, output hashing and file writing are outside the unchanged timed boundary.

Every candidate sample executes 3,000 REAPER columns and 6,000 generated rate
families, with no prepared/generic fallback, generated decline or preparation
failure. Profiling is disabled and each binary's output hash is stable. Full
numerical gates identify the exact binaries used for timing.

## What is implemented

- Portable spectral caches and overlap schedules, shared O2 work, and contiguous
  independent level loops.
- Deterministic Python emission of C11 rate kernels from the actual C model plan.
  Bounded helper sizes, accumulators and interleaving were measured independently.
- Version-2 static kernel attachment, model/recipe fingerprints, partial coverage,
  diagnostics, mismatch rejection, detach and prepared/generic fallback.
- Ordered radiative-transfer layout improvements and fused forward elimination;
  transfer exponentials continue to use standard libm.
- Positive conserving interpolation weights with conditioning checks and libm/
  ordered replay for sensitive or unsupported bins, including mixed zero padding.
- Consecutive OCLO bracket reuse and a 2048-entry cubic spectral exp/pow10 helper.
  Direct formulas below four active levels use scalar evaluation, removing a
  tiny-column Clang regression found during combination testing.

R0–R6 and the follow-up experiments are recorded in the
[phase results](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/docs/REAPER_RESULTS.md). Column grouping was assessed
and rejected on measured throughput. Runtime compiler launching and a dynamic
binary cache were not selected; the deployed route is an ordinary static C11
library with optional statically linked generated C. Python is used during
preparation, not embedded in numerical execution. No C++, ISA intrinsics,
assembly, GPU or vendor math dependency is required.

## Selecting the mode

On branch `reaper`:

```c
tt_model_set_execution(model, TT_EXECUTION_REAPER);
```

The enum value is 2; existing prepared/generic values and the prepared default
are unchanged. The benchmark selects it with `--reaper`. Matching generated
kernels are attached once and reused; absent or incompatible automatic artifacts
leave the ordinary REAPER executor available. An explicit incompatible attachment
returns a diagnostic error while preserving the previous usable attachment.

The measured builds include the selected version-2 static rate artifacts:
GCC uses 32-term helpers and eight accumulators; Clang uses 64-term helpers,
four accumulators, four interleaved outputs and explicit standard `fma`.
Selecting the mode without those artifacts is valid but does not reproduce
these timings. See [generation instructions](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/tools/reaper/README.md#static-rate-generation)
and [usage](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/docs/USAGE.md#opt-in-reaper-execution).

## Numerical contract and validation

| Quantity | Gate |
| --- | --- |
| Standalone spectra, temperature, O2 and rate kernels | Existing normalization and 32 epsilon where specified |
| Six complete-model radiation fields | `abs(a-b) / (epsilon * max(abs(a), abs(b), 1)) <= 64` |
| Actinic flux, spectral irradiance and complete-model rates | Strictly relative 64 epsilon, without a unit-sized absolute floor |
| Zeros, metadata, finiteness and statuses | Preserved and checked separately |

Both final 51-test C/Fortran suites, the 30-test sanitizer suite, both 30-test
hint-disabled suites, scalar fallback and installed consumers pass. Installed
minimal/generated programs run with `PATH=/nonexistent` and only libSystem
linked dynamically. Concurrent-model and artifact lifecycle coverage is retained.

Four primary gates compare 165,382,800 values at maximum 9.913 epsilon.
Held-out generated/interpreted shapes and 16 untuned 300-column gates pass;
the latter compare 278,223,000 values at maximum 11.271 epsilon. The independent
10,000-spectrum interpolation stress test compares 710,370 values at maximum
6.818 epsilon and injects 527 optional-allocation failures. Final secondary
timings retain 96 samples; no case regresses by more than 5%.

The spectral math helper has an independent uniform error bound below
**3.16 epsilon** on its guarded normal domains. Each compiler passes
121,614,882 exp and 121,348,084 pow10 comparisons against 200-bit MPFR,
including every reduction integer and half-integer boundary and neighboring
doubles, at maximum below 1.995 epsilon. All 2048 table entries match an
independent MPFR exp2 calculation with an exact input and 53-bit destination.
Exceptional domains and rounding modes use libm. MPFR/GMP are development-only
oracle dependencies. The [math derivation](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/docs/REAPER_MATH.md) separates
the uniform bound from sampled validation and interpolation conditioning.

Execution is verified on ARM/macOS; x86-64 Linux execution remains unverified.
Portable source is not a claim of demonstrated cross-architecture performance.

## Evidence and resuming

- [Final evidence and every sample](https://github.com/NCAR/TurboTUV/tree/31faffaac395b4e6658eab6e378522b19efd234d/docs/evidence/reaper/spectral-next/final)
- [Verified summary](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/docs/evidence/reaper/spectral-next/summary.json)
- [Reproduction commands and source archive](https://github.com/NCAR/TurboTUV/tree/31faffaac395b4e6658eab6e378522b19efd234d/docs/evidence/reaper/spectral-next)
- [Session handoff](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/docs/REAPER_HANDOFF.md)
- [Plan and clarified completion boundary](https://github.com/NCAR/TurboTUV/blob/31faffaac395b4e6658eab6e378522b19efd234d/REAPER.md)

The handoff records the exact builds, compiler paths, SDK, profiles, rejected
trials and remaining cases. Further tuning is intentionally deferred. Stage
profiles and failed experiments do not prove that the remaining cases cannot
reach 2x.
