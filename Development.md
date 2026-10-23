# Development

## Repository layout

| Path | Contents |
| --- | --- |
| `include/` | the three public headers |
| `src/` | the library ([Architecture](Architecture#source-map)); `src/generated/` holds the compiled data catalogue and O2 coefficients |
| `app/` | the `turbotuv` runner and its JSON/NetCDF writer |
| `bench/` | `turbotuv_bench` and the Fortran `tuvx_bench` |
| `tests/` | C tests, Fortran reference bridges, the runner test, data audit, and `tests/generated/` cases |
| `tools/` | generators, the reference builder and `bench_compare.py` |
| `data/manifest.json` | SHA-256 and upstream revision of every compiled data file |
| `examples/` | TUV-x's example configurations, byte for byte, and `column.c` |
| `third_party/libyaml/` | LibYAML 0.2.5 sources, license and the symbol-prefix header |
| `cmake/` | the package configuration template |
| `docs/` | `USAGE.md`, `PORTING.md` (translation and validation record), `PERFORMANCE.md` |

## Rules for changes

The project's invariants, in order:

1. **Results do not change.** Generic execution reproduces TUV-x's arithmetic:
   - bit-identical with GCC/GFortran;
   - within roundoff with Clang/Flang, under the ceilings in
     [Validation](Validation).

   An optimization must be bit-identical to the generic path on both
   toolchains, checked by `test_prepared`, the benchmark hashes, and the
   reference suites.
2. **No contraction or fast math.** Keep `-ffp-contract=off`. Do not
   reassociate sums, replace divisions with reciprocal multiplications, or
   call a vectorized math library.
3. **Both toolchains.** Build and test with Homebrew GCC 16.2.0 and LLVM 23.1.3,
   including the reference suites, before committing.
4. **Portable C11.** The library uses no intrinsics, extensions, OpenMP, MPI
   or global mutable state. It compiles warning-free with `-Wall -Wextra
   -Wpedantic`. `.clang-format` defines the style.
5. **Errors are statuses.** Validate inputs before changing state, return a
   `tt_status`, and never abort, print or open scientific data files in the
   library.

## Builds

The ordinary build needs only a C compiler and CMake; see
[Getting Started](Getting-Started). Additional configurations:

| Purpose | Configure with |
| --- | --- |
| NetCDF runner | `-DTURBOTUV_NETCDF_OUTPUT=ON` (NetCDF C via pkg-config) |
| Address and undefined-behavior sanitizers | `-DTURBOTUV_SANITIZE=ON` (Clang); run with `ASAN_OPTIONS=detect_leaks=1` for leak checks |
| ThreadSanitizer | `-DCMAKE_C_FLAGS="-fsanitize=thread -fno-omit-frame-pointer"`, then run `parallel_models` |
| Fortran comparisons | the reference variables below |

Under the sanitizers, run the NetCDF runner test with
`ASAN_OPTIONS=detect_leaks=0`. On macOS, LeakSanitizer stalls inside
NetCDF/HDF5 after the file has been written.

## Reference builds

The comparison tests link the original TUV-x, built from a sibling checkout
at revision `ebe5006` (0.17.0), by default `../TUV-x`.

1. **Build the reference** for a toolchain:

   ```sh
   python3 tools/reference.py gcc --prefix <netcdf-fortran> --netcdf <netcdf-c>
   python3 tools/reference.py llvm --prefix <netcdf-fortran> --netcdf <netcdf-c>
   ```

   It copies the TUV-x sources to `build/reference-source`. It applies the
   test-harness portability corrections (see
   [Deviations](Deviations-from-TUV-x#test-harness-corrections)) and
   configures a Release build with `-ffp-contract=off` in
   `build/reference-<toolchain>`. Then it builds and runs TUV-x's 88 tests.
   - `--prefix` is a NetCDF-Fortran installation built with the same
     compiler, and `--netcdf` a NetCDF C installation.
   - TUV-x's Python analyses need NumPy, SciPy and netCDF4.
   - The checkout itself is never modified.
2. **Configure TurboTUV** with the same compilers:

   ```sh
   cmake -S . -B build/c-gcc -DCMAKE_BUILD_TYPE=Release \
         -DCMAKE_C_COMPILER=gcc-16 -DCMAKE_Fortran_COMPILER=gfortran-16 \
         -DTURBOTUV_REFERENCE_BUILD=$PWD/build/reference-gcc \
         -DTURBOTUV_REFERENCE_PREFIX=<netcdf-fortran> \
         -DTURBOTUV_NETCDF_PREFIX=<netcdf-c> \
         -DTURBOTUV_NETCDF_OUTPUT=ON \
         -DPython3_EXECUTABLE=<python with numpy and netCDF4>
   cmake --build build/c-gcc -j
   ctest --test-dir build/c-gcc --output-on-failure
   ```

   For LLVM, use `$(brew --prefix llvm)/bin/clang`, `flang` and
   `build/reference-llvm`. `TURBOTUV_REFERENCE_SOURCE` (default `../TUV-x`)
   locates the checkout.

The test-only bridge `reference_bridge` links `libtuvx.a`, yaml-cpp and NetCDF.
The reference tests run in `tests/reference-runtime`, which links TUV-x's
`data/` and `test/` directories, so error files the Fortran writes stay in
the build tree.

## Tests

A C-only build has 21 tests; a reference build adds 18, for 39 in all.

Most test sources serve two builds. Built alone, as a `*_invariants` test,
a source runs its analytic, invariant and error-handling checks in C. In a
reference build, the same source is also linked with the Fortran bridge as a
`reference_*` test and compares every case with the original routine.

| Subject | C-only test | Reference test | Source |
| --- | --- | --- | --- |
| interpolation, tridiagonal, geometry, calendar, solar position, data catalogue | `numerics` | `reference_numerics` | `test_numerics.c`, `test_reference.c` |
| Delta-Eddington and mixing | `radiation_invariants` | `reference_radiation` | `test_radiation.c` |
| cross sections | `spectral_invariants` | `reference_spectra` | `test_spectra.c` |
| quantum yields and weights | `yield_invariants` | `reference_yields` | `test_yields.c` |
| temperature parameterizations | `temperature_invariants` | `reference_temperature` | `test_temperature.c` |
| actinic flux, irradiance, rates | `rate_invariants` | `reference_rates` | `test_rates.c` |
| O2 bands | `oxygen_invariants` | `reference_oxygen` | `test_oxygen.c` |
| LU factorization and solves | `linalg_invariants` | `reference_linalg` | `test_linalg.c` |
| eigen solver, quadrature, Legendre | `discrete_helper_invariants` | `reference_discrete_helpers` | `test_discrete_helpers.c` |
| discrete-ordinate transfer | `discrete_invariants` | `reference_discrete` | `test_discrete.c` |
| grids, profiles, solar spectra | `profile_invariants` | `reference_profiles` | `test_profiles.c` |
| radiator optics | `optics_invariants` | `reference_optics` | `test_optics.c` |
| configuration parser | `config_invariants` | `reference_config` | `test_config.c` |
| spectra from configuration | `spectrum_invariants` | `reference_spectrum` | `test_spectrum.c` |
| profiles from configuration | `profile_config_invariants` | `reference_profile_config` | `test_profile_config.c` |
| complete models | `model_invariants` | `reference_model` | `test_model.c` |
| host inputs and updates | `model_host_invariants` | `reference_model_host` | `test_model_host.c` |
| the runner (needs Python 3) | `cli` | `reference_cli` | `test_cli.py` |
| locale independence | `locale_independence` | | `test_locale.c` |
| prepared against generic execution | `prepared_execution` | | `test_prepared.c` |
| concurrent models | `parallel_models` | | `test_parallel.c` |

Each test prints its case and comparison counts and its largest error, as
recorded in [Validation](Validation#results).

## Generated files

Generated files are checked in. Most generators record the hashes of the
TUV-x sources they read and have a check mode:

| Generator | Writes | Check |
| --- | --- | --- |
| `tools/embed_data.py` | `src/generated/data.inc`, `src/generated/oxygen.inc`, `data/manifest.json` | `--check` |
| `tools/embed_data.py --test-fixtures` | `tests/generated/data.inc`, `tests/generated/data_manifest.json` (110 test inputs) | `--check --test-fixtures` |
| `tools/generate_spectrum_cases.py` | `tests/generated/spectrum_cases.inc` | `--check` |
| `tools/generate_profile_cases.py` | `tests/generated/profile_cases.inc` | `--check` |
| `tools/generate_model_cases.py` | `tests/generated/model_cases.inc`, `host_model_cases.inc` | `--check` |
| `tools/generate_reference_spectra.py`, `generate_reference_yields.py` | Fortran dispatch to the original spectral classes | regenerate, then `git diff --exit-code` |
| `tools/generate_reference_discrete.py` | private discrete-ordinate helpers, extracted verbatim | regenerate, then `git diff --exit-code` |

The generators need NumPy, netCDF4 and the TUV-x checkout; building the
library does not. To audit the compiled data against the original files:

```sh
python3 tests/verify_data.py build/c-gcc/tests/dump_data
#   190 datasets: 4547069 compiled bytes verified exactly
python3 tests/verify_data.py build/c-gcc/tests/dump_fixtures --manifest tests/generated/data_manifest.json
#   110 datasets: 1884240 compiled bytes verified exactly
```

## Adding a spectral kind

1. Add the kind to the enum in `include/turbotuv.h` and its configuration
   name to `tt_cross_section_name` (`src/spectra.c`) or
   `tt_quantum_yield_name` (`src/yields.c`).
2. Translate the Fortran kernel into the switch of `tt_cross_section` or
   `tt_quantum_yield`. Keep its operations and their order, its literals, and
   which profiles it reads.
3. Add its table requirements to the validator in `src/spectral_validation.h`
   and its accepted keys to `spectrum_keys` in `src/spectrum.c`, exactly as
   the Fortran constructor validates them.
4. Classify it in `src/spectrum_plan.c`:
   - in `cs_prepare` or `qy_prepare`, decide which wavelengths are constant
     and precompute wavelength-only subexpressions;
   - in `cs_evaluate` or `qy_evaluate`, evaluate the varying wavelengths with
     the kernel's expressions.

   If in doubt, mark a wavelength varying: the result is the same, only
   slower.
5. Add Fortran dispatch through the reference generators and cases through
   `generate_spectrum_cases.py`.
6. Run both toolchains. The reference spectra suite must pass. In
   `prepared_execution`, the new kind must match the generic kernel bit for
   bit, and the guard must not reject its classification.

## Branches and tags

| Ref | Meaning |
| --- | --- |
| `main` | exact prepared execution and its documentation |
| `reaper` | opt-in roundoff-gated optimization; TS1/GCC achieves an additional 2x over frozen prepared main; [handoff](REAPER#evidence-and-resuming) |
| `baseline` | the reviewed direct translation with the benchmark (`3376e9d`), kept unchanged as the performance reference |
| `v0.1.0-baseline` | annotated tag on the same commit |

Commits are made after both toolchains pass, and pushed to `origin`.
