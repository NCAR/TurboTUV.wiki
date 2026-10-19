# Deviations from TUV-x

TurboTUV computes what TUV-x computes, in the same order. With GCC/GFortran,
complete-model results are bit-identical; with Clang/Flang they agree within
one relative ε. This page lists every place where the C code deliberately
behaves differently, and the conventions it keeps on purpose even where they
look like mistakes.

## Undefined behavior given a definition

Where the Fortran reads memory it never wrote, or stops the program, C
defines a result or returns an error. Comparisons exclude the undefined
Fortran entries.

| Case | TUV-x | TurboTUV |
| --- | --- | --- |
| Top entry of the vertical air column (`tt_air_mass`) | left unwritten | defined |
| O2 band optics when every slant column is below the tabulated range | indexes outside its array | uses TUV-x's tabulated limiting values |
| Aerosol radiator with a single optical-depth sample | uses unallocated arrays | uniform layer depth |
| Cl2 cross section at midpoints | allocates an extra, undefined row | evaluates exactly the levels requested |
| HNO3 and H2O2 cross sections | ignore the midpoint flag | evaluate exactly the temperatures supplied |
| Mixing an empty radiator collection | dereferences the first radiator | defined; same arithmetic as one zero-depth absorber |
| Conserving interpolation from a source that does not cover the target | assumes the source is padded to cover it | returns `TT_RANGE` |
| Discrete ordinates: complex eigenvalues | stops the program (`ERRMSG`) | returns `TT_RANGE` |
| Discrete ordinates: eigenvectors of a zero 2×2 matrix | divides 0 by 0 (NaN) | the identity |
| Discrete ordinates: albedo perturbation search | unbounded loop | stops after 20,000,002 steps with `TT_RANGE` |
| Extraterrestrial-flux profile fields other than the midpoints | unset | zero |

## Inputs rejected that TUV-x accepts

TUV-x continues with some inputs and produces NaN or garbage. TurboTUV rejects
them with a status (`TT_INVALID`, `TT_RANGE` or `TT_SINGULAR`) and a message:
- nonpositive or nonfinite temperatures in temperature-dependent spectra.
  Temperature-independent spectra ignore temperature, as in TUV-x;
- negative or nonfinite air densities in density-dependent quantum yields;
- grids that are not strictly increasing, and nonfinite profile values;
- optical depths below 0, single-scattering albedos outside [0, 1], and
  asymmetry factors with |g| ≥ 1 in Delta-Eddington or |g| > 1 in mixing;
- surface albedos outside [0, 1];
- singular tridiagonal and banded systems (`TT_SINGULAR`);
- a zero Burkholder `B`, a nonpositive O2 `scale factor`, and a nonpositive
  heating `energy term`;
- malformed datasets from a resolver, and NaN or unordered temperatures in
  temperature tables;
- a wavelength grid whose edges cut the O2 bands it spans, and an O2
  parameters file other than the compiled one;
- nonfinite host updates, and host radiators or radiation of the wrong shape.

None of these occur in the shipped configurations.

## Conventions kept on purpose

These look like mistakes but are TUV-x's behavior. TurboTUV reproduces them
because changing any of them would change results.

- **Radiation scale.** TUV-x multiplies all six radiation fields by its
  Earth-Sun distance argument directly, not by an inverse square. TurboTUV
  does the same; pass 1 for unscaled fields.
- **Time zones.** Solar zenith angles use time + time zone; Earth-Sun
  distances use time − time zone.
- **Default-REAL literals.** Where the Fortran writes a single-precision
  literal in double-precision arithmetic, such as `1.e36` for a blocked beam
  or `1.e-5` for spectral padding, C converts the same `float` value
  (`(double)1.e36f`).
- **π.** TUV-x uses the truncated `3.1415926535898` in most routines and full
  precision in parts of the discrete-ordinate solver. Each C routine uses the
  value its Fortran original uses.
- **Planck's constant.** TUV-x's value 6.626068 × 10⁻³⁴ J s, not the 2019 SI
  value.
- **Overhang folding.** The fractional interpolators' `fold in` mixes bin
  totals and densities, as TUV-x does.
- **Linear interpolation** returns zero at and beyond the last source point.
- **Ozone.** The O3 constructor replaces the warm Hartley-Huggins column,
  and quantum yields use their own upper-boundary padding.
- **Summation order.** Rates sum over wavelength in ascending order for each
  level, and every expression keeps its operand order. The library is
  compiled with `-ffp-contract=off` and without fast math.
- **Aerosol `Alpha`.** TUV-x reads the key but rejects it in validation, so
  the exponent is always 1.
- **Aerosol `550 nm optical depth`.** Its default of 0 normalizes the
  aerosol column to zero. A configuration that omits the key gets no aerosol,
  as in TUV-x.

## Scope

Not ported:
- MPI packing and unpacking of models: each rank builds its own model;
- diagnostic output files: `enable diagnostics` is accepted and ignored;
- the output-writer configuration;
- the legacy `oldtuv` program.

Different by design:
- **Runner output.** `turbotuv` writes its own JSON or NetCDF format (see
  [Command-Line Runner](Command-Line-Runner)). In NetCDF, time is the leading
  dimension, where the Fortran writer places it last. Radiation units are
  marked dimensionless, which the fields are.
- **Fixed wavelength grid.** A model's wavelength grid cannot be updated
  after construction, because its spectra are prepared on it. Height grids
  and all profiles can be updated.
- **Data.** Scientific data are compiled in. A configuration path selects a
  catalogue entry; no file is opened, so the working directory does not
  matter.
- **Errors.** Every failure returns a status and a message with the
  configuration location. Nothing stops the process or writes files.
- **Locale.** Numbers are read the same way in every locale.

## Test-harness corrections

To run TUV-x's own 88 tests on both toolchains, `tools/reference.py` applies
corrections to an isolated copy of the test harness. The numerical code and
tolerances are unchanged:
- legacy default-real promotion for Flang;
- portable temporary files instead of GNU-only `sed -i`;
- rewinding a reopened legacy CH2O input;
- passing a C++ placeholder test's large structs by pointer. The by-value
  call crashed under Flang on Darwin/arm64.
