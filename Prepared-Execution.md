# Prepared Execution

This page describes the two exact execution modes. The separate `reaper`
branch adds an opt-in, roundoff-gated mode and an additional 2x result on
TS1/GCC; see [REAPER](REAPER). The modes below retain their exact contracts.

TurboTUV can run a column in two ways, with bit-identical results:

- **Generic** (`TT_EXECUTION_GENERIC`) is the direct translation of TUV-x.
  Every run calls the public kernels in sequence: every spectrum at every
  level and wavelength, then radiator mixing, then the transfer solver, then
  each rate as a sum over every wavelength.
- **Prepared** (`TT_EXECUTION_PREPARED`, the default) does work that cannot
  change between columns once, when the model is built. The rest runs in
  kernels arranged for the hardware. Every output value is the generic value,
  bit for bit.

```c
tt_model_set_execution(model, TT_EXECUTION_GENERIC);   /* the direct translation */
tt_model_set_execution(model, TT_EXECUTION_PREPARED);  /* the default */
```

A column runs 4.3–7.6x faster than the baseline and 5.4–6.8x faster than the
original Fortran TUV-x; see [Performance](Performance). The generic path is
the reviewed baseline code, unchanged. It remains the reference for every
test and the fallback for every input the prepared path does not cover.

## Why there was room

Sampled profiles of the baseline showed that radiative transfer was not the
main cost:
- **tuv_5_4**: 78% of a column went to evaluating cross sections and quantum
  yields, including their `exp`, `log` and `pow` calls. Delta-Eddington
  transfer took 8.5% and the rate integrals 6.5%.
- **ts1_tsmlt**: the 20 temperature-parameterized cross sections alone took
  42%. Each was re-evaluated at every level, with a conserving regrid per
  level.

Most of that work cannot change between columns:
- only 5.7% (tuv_5_4) and 8.2% (ts1_tsmlt) of the cross-section and yield
  values vary with the atmospheric state;
- 61 of 109 and 30 of 73 reactions have spectra entirely independent of it.

TUV-x itself repeats this work by design, because it evaluates every
calculator on demand. [Performance](Performance#against-the-original-tuv-x)
cites the Fortran routines responsible.

## Design

The prepared path has three parts:
- `src/spectrum_plan.c`: spectrum plans;
- `src/model_plan.c`: rate terms and the prepared run;
- `src/radiation_block.c`: blocked Delta-Eddington transfer.

`tt_model_create` builds the plan as its last step. If the plan cannot be
built, for example for lack of memory, the model still works and runs
generically.

### Spectrum plans

A plan is built for every cross section and quantum yield that a model
evaluates. It classifies each wavelength:

- **Constant**: the kernel's own branches and data make the value
  independent of temperature and air density. Examples:
  - base tables and Taylor-series yields;
  - wavelengths outside a kernel's temperature-dependent band;
  - a zero base value under a bounded exponential factor;
  - temperature tables whose columns are all equal at that wavelength
    (interpolating between equal values returns that value for any fraction);
  - yields whose branches depend on wavelength alone.

  Constant values are taken from the generic kernel itself, evaluated once
  on a reference column.
- **Varying**: everything else. A varying wavelength is evaluated with the
  generic kernel's own expressions, rearranged only by hoisting
  subexpressions:
  - those of wavelength alone, computed when the plan is built: for example
    `log(329.5/λ)` for Cl2 or `pow(λ − λ₀, p)` for the exponential
    parameterization;
  - those of level alone, computed once per run: for example the acetone
    yield's eleven `pow` calls.

  All remaining operations keep the generic order.

**The guard.** Each classification is checked by evaluating the generic kernel
on three reference columns of 12 levels. Their temperatures run from 100 to
9,000 K and their air densities from 0 to 10²¹ cm⁻³, chosen to cross every
clamp and branch of every kernel. A wavelength classified as constant must
give bit-identical values at all 36 levels. If any does not, the
classification is wrong, and that spectrum falls back to generic evaluation at
every wavelength. The tests require that this never happens.

**The temperature limit.** Some constant classifications rely on an
exponential staying finite, for example a zero base times `exp(…)`. They
therefore hold only up to a temperature limit of 10⁴ K, and a column with
any hotter level runs generically.

**Parameterized cross sections.** A `temperature based` cross section is
evaluated at each level on its own wavelength grid, padded and regridded by
conserving interpolation. The plan precomputes the padded grid and the powers
of the exponential form. It then recomputes only the target bins that overlap
parameterized points, with the same conserving arithmetic. The other bins are
constant.

**Sharing.** Two plans with equal prepared data, meaning the same tables,
options and parameterization, produce equal values. A model evaluates them
once per run and shares the rows; for example, the O3 cross section of two
reactions.

### Rates as terms

`src/model_plan.c` turns each photolysis, heating and dose rate into a list of
terms in ascending wavelength order. Each term has one of four kinds:

| Kind | Cross section | Quantum yield | Term evaluated |
| --- | --- | --- | --- |
| constant | constant | constant | `F · v`, with `v = σφ` (or `ε·σφ` for heating) formed as the generic rate forms it |
| cross | varying | constant | `F · (σ_z · φ)` |
| yield | constant | varying | `F · (σ · φ_z)` |
| both | varying | varying | `F · (σ_z · φ_z)` |

Each product keeps the generic expression's operand order. Dose rates are
constant terms with the precomputed weight.

**Zero terms are omitted.** A constant term whose product is zero, such as a
yield of 0 outside a band, is dropped. This is exact for three reasons:
- a sum that starts at +0 never becomes −0;
- adding +0 or −0 to it leaves it unchanged;
- `F · 0` is ±0 for any finite flux.

Every prepared run checks that the actinic flux and irradiance are finite
before integrating. A nonfinite flux sends the column to the generic path,
where `∞ · 0` would give NaN as it should.

**Tiling.** The sums are computed for tiles of 16 levels, so that the
partial sums stay in registers while the terms stream past. At each level,
the wavelength order of the sum is the generic one. Measured, the tiles save
5–11 µs per column with GCC but double the rate stage with Clang; see
[Speedup by optimization](Performance#speedup-by-optimization).

The O2 photolysis reaction takes its cross section in the Lyman-alpha and
Schumann-Runge bins from the O2 band parameterization, evaluated once per run
for all reactions that apply the bands.

### Blocked Delta-Eddington

`src/radiation_block.c` solves Delta-Eddington transfer for blocks of 16
wavelengths in lock step. Each wavelength is an independent problem, but all
share the ray geometry and loop structure. Each lane performs exactly the
arithmetic of `tt_mix_radiators` (one moment) followed by
`tt_delta_eddington` for its wavelength:

1. **Mixing and delta scaling** (`scale_layers`): radiators are mixed into
   depth, albedo and asymmetry, and delta-scaled, in one pass.
2. **Slant depths** (`slant_depths`): the slant optical depth of each level.
   `exp(−τ_slant)` is evaluated once per level. The generic code evaluates the
   same value up to four times; each evaluation gives the same result, so one
   suffices.
3. **Coefficients** (`coefficients`): the two-stream coefficients and
   particular solutions of each layer.
4. **Solution** (`solve`): the tridiagonal rows are assembled inside the
   elimination, without storing the matrix. The elimination is that of
   `tt_tridiagonal`.
5. **Output** (`output`): the six fields, multiplied by the radiation scale as
   they are formed.

Lanes past the end of the grid repeat the last wavelength, and their results
are discarded. The data layout puts the 16 lanes of each quantity
contiguously, so the compiler vectorizes across lanes from the layout alone,
with no intrinsics or pragmas.

### The prepared run

`tt_model_plan_run` follows `tt_model_run` step by step:

1. Check that temperatures are positive, finite and at most the plans' limit,
   and that air densities are finite and nonnegative.
2. Compute the geometry, air columns and O2 slant columns, using the generic
   functions.
3. Gas radiator optical depths: columns times the planned cross sections at
   layer midpoints, constant wavelengths from the constant values.
4. O2 band optical depths.
5. Radiation:
   - Delta-Eddington: blocked, with the scale fused into the output;
   - discrete ordinates: the generic mixing and solver, then scaled;
   - from host: the supplied fields, scaled.
6. Actinic flux and irradiance, then the check that both are finite.
7. Evaluate the varying rows of every shared spectrum, and the O2 band cross
   sections.
8. Integrate every rate over its terms.

### Falling back

A prepared run returns without a result, and the generic sequence runs the
column from the start, whenever:
- an input is invalid: nonfinite values, a negative column, a bad optical
  property or a singular system;
- a temperature exceeds 10⁴ K;
- the radiation is not finite.

The generic run then computes the result or reports the error. Results and
error statuses are therefore those of the generic path for every input, by
construction. Only result and work storage are touched before the fallback,
and the generic run overwrites both.

## What each part contributes

Switching off one optimization at a time shows what each contributes.
[Performance](Performance#speedup-by-optimization) gives the method and the
full tables. Share of the time saved from generic to prepared execution:

| Optimization | tuv_5_4 Clang | tuv_5_4 GCC | ts1_tsmlt Clang | ts1_tsmlt GCC |
| --- | ---: | ---: | ---: | ---: |
| Spectrum plans | 83% | 86% | 76% | 79% |
| Parameterized cross sections: affected bins only | 0% | 0% | 7% | 5% |
| Equal spectra shared | 1% | 1% | 2% | 2% |
| Rate terms, net | 7% | 6% | 4% | 4% |
| Blocked Delta-Eddington | 10% | 8% | 9% | 9% |
| O2 band cross sections once per run | 0% | 0% | 1% | 1% |
| **Speedup, generic → prepared** | **5.16x** | **7.63x** | **4.32x** | **4.72x** |

- **Spectrum plans dominate.** Alone, they make a column 2.8–3.9 times
  faster. GCC gains most because its generic spectral kernels are the
  slowest.
- **Sharing and the plans overlap.** Most equal spectra are constant, so once
  the plans precompute them, sharing saves only 30–70 µs. Without the plans
  it would save 1.1–1.9 ms per tuv_5_4 column.
- **The rate-term gain is net of two costs.** Omitting zero products and
  precomputing constant products save 0.3–0.85 ms per column. Per term,
  however, the term loop is slower than the generic sweep. With Clang, the
  16-level tiles also double the rate stage; without them, Clang columns
  would be 5–12% faster.
- **The blocked solver gains in two ways.** Running 16 wavelengths in lock
  step gives 55–70% of its gain. Fusing the mixing and scale, evaluating each
  `exp` once and building rows in the elimination give the rest.

## Why the results are exact

Prepared execution changes when values are computed and which ones are
recomputed. It never changes what is computed:
- **Constant values** come from the generic kernel itself.
- **Varying values** use the generic expressions with the same operations in
  the same order. Hoisting an exact subexpression gives the same double,
  because `log(329.5/λ)` is the same computation whenever it is evaluated.
- **No new rounding.** No fused multiply-add is introduced: the library is
  compiled with `-ffp-contract=off`. There is no fast math and no vectorized
  math library. `exp`, `log` and `pow` are the platform's scalar libm calls,
  as in the generic path. Vectorized code uses only operations that IEEE 754
  rounds correctly, and so identically in vector and scalar form: add,
  subtract, multiply, divide and square root, plus the exact `fabs`, `fmin`,
  `fmax` and `copysign`.
- **Sums** keep their order, and only exact zeros are omitted, under the
  finiteness check.
- **Fallback.** Inputs outside these assumptions go to the generic path.

## Adapting TurboMICM

The design adapts TurboMICM's reference solution (`../TurboMICM/fable`) for a
chemistry solver to TUV-x. That solution has four parts:
- data ordered for vectors, with lanes processed in lock step;
- specialized kernels prepared from the mechanism;
- a fingerprint, so that stale kernels cannot run;
- the generic kernels, kept as the fallback and the test reference.

| TurboMICM | TurboTUV |
| --- | --- |
| Generated C for a mechanism's sparse system | Plans built from the model's own prepared spectra. This was the original exact-path design; the later opt-in [REAPER](REAPER) branch also selects generated C rate kernels after measurement. |
| A fingerprint guards against stale generated kernels | A plan is derived from the model when the model is built, so it cannot go stale |
| Blocks of grid cells in lock step | Blocks of 16 wavelengths in lock step |
| Generic kernels as fallback and reference | The generic path, selectable, the fallback for every unusual input |
| An optional "fast" mode, reassociating sums and using reciprocals | Not needed: every transformation is exact |

## Costs

Prepared execution costs memory and construction time once per model:

| | tuv_5_4 | ts1_tsmlt |
| --- | ---: | ---: |
| Peak memory, baseline → prepared | 12.5 → 17.1 MB | 10.5 → 13.6 MB |
| Model construction, baseline → prepared | 13.0 → 16.5 ms | 13.0 → 14.8 ms |

Most of the extra memory is the per-run rows of the varying spectra. The
extra construction time, 3.5 ms for tuv_5_4 and 1.8 ms for ts1_tsmlt, is less
than the time saved by the first column.

## Limits

- Discrete-ordinate transfer uses the generic solver. Its spectra and rates
  are prepared, but the blocked solver covers Delta-Eddington only.
- With the `from host` solver, only spectra and rates are prepared.
- Scalar `exp`, `pow` and `log` calls remain prominent in this historical
  profile. The selected slant-depth implementation also does O(levels²) work
  per wavelength. Neither observation proves those costs irreducible; see
  the subsequent [REAPER](REAPER) results.

[Performance](Performance#further-opportunities) lists the opportunities that
remain.

## Validation

`tests/test_prepared.c` compares the prepared path with the generic path, bit
for bit:
- every spectrum plan against its generic kernel, for all 912 cross-section
  and quantum-yield configurations of the spectrum test catalogue, at 41
  levels with randomized and branch-edge temperatures and densities;
- the blocked solver against mixing plus `tt_delta_eddington` on 550
  atmospheres:
  - 1–81 layers and zenith angles 0–180°;
  - vacuum, thin and thick layers, pure scattering, surface albedos 0–1;
  - partial and multiple blocks;
- all 26 runnable model configurations on 14 perturbed columns each:
  - daylight, twilight and night;
  - a level beyond the temperature limit and an invalid level;
  - every field, rate and radiator view, the run statuses and the error
    messages.

That is 124,035,553 identical values per toolchain. In addition:
- the reference suites run the prepared path by default and still match the
  Fortran, bit-identical with GCC/GFortran;
- the host-model suite runs every column both ways;
- the benchmark hashes every output of 300 columns from the baseline and
  prepared builds, which are equal.

See [Benchmarking](Benchmarking).
