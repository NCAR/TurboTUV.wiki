# Validation

TurboTUV was accepted against the original Fortran, not against TUV-x's
percent-level regression tolerances. Every translated routine is compared with
the routine it translates, on the same inputs, at double-precision roundoff,
with two compiler families. The record of each step is in
[docs/PORTING.md](https://github.com/NCAR/TurboTUV/blob/main/docs/PORTING.md).

The later opt-in `reaper` branch has separate 32/64-epsilon field gates and
expanded numerical, lifecycle, sanitizer and deployment checks. Its final
51-test C/Fortran suites and independent math evidence are recorded on
[REAPER](REAPER#numerical-contract-and-validation). The historical translation
comparisons below retain their original scope.

## Method

- **The original as a library.** `tools/reference.py gcc|llvm` builds the
  sibling TUV-x checkout (revision `ebe5006`, 0.17.0) with Homebrew
  GCC/GFortran 16.2.0 or Clang/Flang 23.1.3.
- **A test-only bridge.** `tests/reference_*.F90` calls the original
  constructors and calculators from C tests. Production code never calls
  Fortran.
  - Private Fortran helpers that cannot be called from outside, such as parts
    of the discrete-ordinate solver, are extracted verbatim into a test-only
    module, with source provenance. The original library is unchanged.
- **The same inputs.** Each test builds its cases from:
  - the original unit, regression and example inputs;
  - boundary values, including adjacent floating-point values at every cutoff
    and branch;
  - randomized states;
  - analytic cases.
- **Error in units of machine epsilon.** Each comparison computes |C − Fortran|
  relative to a scale chosen for the quantity, in units of ε:
  - most values use their own magnitude;
  - transfer fields use the incident-flux normalization;
  - solar angles use 90°, because of cancellation near the horizon.

  Exact zeros must match. Each suite has a ceiling: 32 units for kernels, 64
  for transfer and complete models. Every suite passes below its ceiling, and
  most are bit-identical.
- **Two toolchains.** GCC/GFortran and Clang/Flang are compared separately: C
  built with GCC against Fortran built with GFortran, and likewise for LLVM.
  Both use `-ffp-contract=off` and no fast math.
- **Undefined reference behavior is not copied.** Where the Fortran reads or
  leaves undefined memory, C defines the result, and the comparison excludes
  that entry. Each case is documented in
  [Deviations from TUV-x](Deviations-from-TUV-x).

## Results

All 39 tests pass with both toolchains at the current `main` (rerun
2026-10-19). Comparisons per toolchain, with the largest error in units of ε:

| Suite | Cases | Comparisons | GNU | LLVM |
| --- | --- | ---: | ---: | ---: |
| interpolation, tridiagonal, geometry, air mass, calendar, solar position | | 863,465 | 2 | 2 |
| Delta-Eddington and radiator mixing | 275 atmospheres | 377,125 | 11.1 | 11.1 |
| 26 cross-section kernels | 25 temperatures, 1,464 wavelengths | 951,643 | 0.624 | 0.624 |
| 21 quantum yields and 13 spectral weights | | 1,295,363 | 13.5 | 13.5 |
| 4 temperature parameterizations | | 417,727 | 0 | 0 |
| actinic flux, irradiance, photolysis, heating, dose | up to 1,023 bands, 81 levels | 53,821 | 0 | 0 |
| O2 Lyman-alpha and Schumann-Runge | | 318,240 | 0 | 0 |
| dense and band LU, condition estimate | orders 1–81 | 753,290 | 0 | 0 |
| discrete-ordinate eigen solver, quadrature, Legendre | orders to 32 (quadrature to 256) | 100,460 | 0 | 0 |
| discrete-ordinate transfer, 2–32 streams | 4,400 atmospheres | 16,368,400 | 46 | 46 |
| grids, profiles, solar spectra, host updates | 698 cases | 541,858 | 5.85 | 5.85 |
| gas, aerosol and NetCDF radiator optics | 432 cases | 2,316,702 | 0.556 | 0.556 |
| prepared spectra from configuration | 970 cases | 7,189,693 | 0 | 0.981 |
| profiles from configuration | 237 cases | 87,105 | 0 | 0 |
| complete models | 27 configurations, 380 runs | 30,117,173 | 0 | 0.999 |
| host-supplied state and column updates | 528 runs | 8,769,552 | 0 | 0.866 |
| runner output, including the original executable's | | 980,172 | 0 | 0 |
| **total** | | **71,501,789** | | |
| configuration parsing | 281 documents | 26,385 checks | exact | exact |

With GCC/GFortran, every complete-model, host-model and runner result is
bit-identical to TUV-x. With Clang/Flang they differ by at most one relative
ε. The largest error anywhere is 46 ε, in discrete-ordinate transfer. That is
double-precision roundoff, within the suite's 64 ε ceiling.

`docs/PORTING.md` records the 2026-10-18 run, 71,501,781 comparisons. The
review added one O3 profile case (8 comparisons), which gives the total above.

### What the cases cover

- **Transfer**:
  - 1, 2, 5, 16 and 81 layers;
  - 11 solar angles from overhead to night;
  - vacuum, thin and thick layers, pure scattering, nearly conservative
    scattering, Rayleigh mixing;
  - surface albedos from 0 to 1, and absorption-depth truncation;
  - all 16 even stream counts.
- **Spectra**:
  - every constructor in both examples, all modern spectral unit-test inputs,
    and the production reaction and weight catalogues;
  - merged files, point data, all interpolators, overrides, extrapolation;
  - all four parameterizations, and neighboring floating-point values at
    every cutoff.
- **Models**:
  - both examples, every radiator regression configuration, and the
    production photolysis and dose catalogues;
  - heating, nonuniform columns, bright surfaces, vacuum, negative host
    radiation, omitted irradiance;
  - 17 malformed configurations.
- **Host updates**: 48 changing columns in daylight, twilight and night;
  omitted fields; duplicate names, wrong shapes and NaN rejected.

## Further checks

| Check | Result |
| --- | --- |
| TUV-x's own 88 tests, with harness portability fixes | 88/88 on both toolchains (2026-10-18) |
| Original executable's example output files | bit-identical |
| Prepared versus generic execution | 124,035,553 values identical per toolchain |
| Four concurrent models versus serial runs | 4,410,208 values identical |
| Model built under a `,`-decimal locale (`de_DE.UTF-8`) | 32,065 values identical to the C locale |
| Compiled data audit | 190 datasets, 4,547,069 bytes, exact |
| Test-fixture data audit | 110 datasets, 1,884,240 bytes, exact |
| Address, undefined-behavior and leak sanitizers | 20 C tests and the runner pass (see below) |
| ThreadSanitizer | concurrency test passes |
| Clang static analyzer | no findings in model construction, updates, runs or output (2026-10-18) |
| Installed CMake package | GCC static and Clang shared consumers pass (2026-10-18) |

The NetCDF runner test runs with `ASAN_OPTIONS=detect_leaks=0`: on macOS,
LeakSanitizer stalls in the NetCDF/HDF5 library after the file has been
written. Address and undefined-behavior checks stay on, and the JSON-only
runner passes with leak detection.

The upstream suite needed test-harness corrections only. These were Flang's
legacy real-kind promotion, BSD `sed`, rewinding a reopened legacy input
file, and passing large structs to a C++ placeholder by pointer. They are
applied to an isolated copy; the original checkout, its equations and its
tolerances are unchanged.

## The independent review

On 2026-10-19 an independent review:
- compared every translated routine with the Fortran again;
- fuzzed the parsers and solvers;
- injected allocation failures;
- exercised inputs that the reference suites do not reach.

It found no memory errors and corrected these defects, each with a
regression test:

1. **Aerosol default.** A missing `550 nm optical depth` now defaults to 0, as
   in TUV-x, which normalizes the aerosol column to zero. C used −1, which
   skipped the normalization and changed rates by up to 2%, as verified
   against the original executable.
2. **O3 sample extension.** TUV-x appends 1-km points by accumulating the
   coordinate until one lies above the grid top, and C now does the same. C
   had counted floor(top − last) + 1 points, one too few when the difference
   rounds just below an integer, which zeroed the top edge. The shipped data
   were unaffected.
3. **Key validation.** Configuration mappings are validated as TUV-x
   validates them (see [Configuration](Configuration#validation)). Merged
   files and point data are accepted only by base cross sections. C had
   merged temperature tables under the last file's temperatures.
4. **Locale independence.** Numbers in configurations and data tables are
   read the same way in every locale. A host with a `,` decimal point could
   not build a model. The conversion is verified bit for bit against the "C"
   locale for all 186,533 numeric tokens in the embedded data.
5. **Profile checks.** Spectra validate the temperatures and densities their
   formulas use. Temperature-independent kinds accept a 0 K level, as in
   TUV-x.
6. **Malformed data.** Malformed resolver datasets, NaN or unordered table
   temperatures, a zero Burkholder B and a nonpositive O2 scale factor are
   rejected when the model is built. Before, they overread memory or failed
   every run.
7. **Runner and parser.** Output files get the replaced file's mode (or the
   umask default), not 0600. A failed run leaves its JSON unterminated. Memory
   exhaustion while checking for a second document reports `TT_MEMORY`.
   Duplicate keys in large mappings are found in O(n log n).
8. **JPL06 files.** O3 JPL06 file entries are validated as TUV-x validates
   them.

The reviewed translation is the baseline: branch `baseline`, tag
`v0.1.0-baseline`. The JPL06 key fix came just after it and changes no
results.

## Prepared execution

Prepared execution, the default since 2026-10-19, is validated against the
generic path, bit for bit. The reference suites above run it by default. See
[Prepared Execution](Prepared-Execution#validation).

## Reproducing

See [Development](Development#reference-builds) for building the references
and running the suites.
