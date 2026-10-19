# Architecture

## Design principles

- **Portable C11.** The library depends on the C standard library and libm
  only. It uses no intrinsics, OpenMP, MPI or platform APIs, and builds and
  passes the same tests with GCC and Clang.
- **The original arithmetic.** Every kernel performs TUV-x's floating-point
  operations in TUV-x's order, including default-REAL literals and historical
  conventions, compiled without contraction (`-ffp-contract=off`) or fast math.
  This is what makes bit-identical results possible.
- **Explicit status and ownership.** Functions return `tt_status` (`TT_OK`,
  `TT_INVALID`, `TT_RANGE`, `TT_MEMORY`, `TT_SINGULAR`, `TT_NOT_FOUND`). Nothing
  aborts or prints. A failed constructor leaves its output unchanged. Callers
  own the arrays they pass; models own everything they build, and their views
  stay valid until the model is destroyed.
- **No mutable global state.** Configuration documents and the compiled data
  catalogue are immutable and can be shared by threads. Each model owns its
  scratch arrays, so independent models run concurrently.
- **Data compiled in.** All 190 TUV-x data files are embedded as exact
  hexadecimal doubles (NetCDF) or original bytes (text tables). Configuration
  paths select catalogue entries; the library never opens a data file.

## Public interface

| Header | Functions | Contents |
| --- | ---: | --- |
| `turbotuv.h` | 51 | status strings; interpolation; tridiagonal and LINPACK solvers; data catalogue; grids and profiles; solar position and fluxes; spherical geometry and air mass; gas, aerosol and NetCDF radiator optics; radiator mixing; Delta-Eddington and discrete-ordinate solvers; 26 cross sections, 21 quantum yields and 13 spectral weights; temperature parameterizations; actinic flux, irradiance and rates; O2 bands |
| `turbotuv_config.h` | 14 | immutable JSON/YAML document and node API |
| `turbotuv_model.h` | 21 | grids and profiles from configuration; prepared spectra; complete models, host inputs and updates, execution modes |

The headers document every unit, array shape and ownership rule.

## Source map

| Layer | Files | Role |
| --- | --- | --- |
| Numerical foundations | `numerics.c`, `linalg.c`, `geometry.c` | interpolation (linear, conserving, fractional source/target, overhang fold), tridiagonal solve, dense and band LU with condition estimate, spherical ray geometry, air mass, calendar and solar position |
| Data | `data.c`, `generated/data.inc`, `tables.c`, `decimal.c` | compiled catalogue and lookup; text-table parsing; locale-independent number conversion |
| Grids and profiles | `grid.c`, `profiles.c`, `solar_flux.c` | grid construction and updates; linear, air, O2, O3 and solar profiles; merged extraterrestrial flux |
| Spectral kernels | `spectra.c`, `yields.c`, `weights.c`, `temperature.c` | cross sections, quantum yields, spectral weights, temperature parameterizations |
| Prepared spectra | `spectrum.c`, `spectrum_temperature.c`, `spectral_validation.h` | spectra built from configuration on a fixed wavelength grid: table regridding, padding, overrides, options |
| Optics and transfer | `optics.c`, `radiation.c`, `discrete.c`, `discrete_eigen.c`, `discrete_quadrature.c`, `oxygen.c` | radiator optics and mixing, Delta-Eddington, discrete ordinates (eigen solver, quadrature), O2 Lyman-alpha and Schumann-Runge bands |
| Rates | `rates.c` | actinic flux, spectral irradiance, photolysis, heating, dose |
| Configuration | `config.c`, `build.c`, `profile_config.c` | LibYAML-backed node API; builder helpers and key validation; profiles and grids from configuration |
| Model | `model_build.c`, `model_run.c`, `model_host.c` | model construction, the generic run sequence, host inputs and updates |
| Prepared execution | `spectrum_plan.c`, `model_plan.c`, `radiation_block.c` | spectrum plans, rate terms, blocked Delta-Eddington ([Prepared Execution](Prepared-Execution)) |
| Programs | `app/main.c`, `app/output.c`, `bench/turbotuv_bench.c`, `bench/tuvx_bench.F90` | runner, its JSON/NetCDF writer, benchmarks |

`src` holds about 8,000 lines of C. `tools/embed_data.py` generates the
data catalogue (`src/generated/data.inc`, 14.8 MB) and the O2 Chebyshev
coefficients (`src/generated/oxygen.inc`).

## The model

`tt_model_create` builds, from one configuration, the following, each with a
name:
- the grids (height, wavelength, optional time);
- the profiles (temperature, air, O2, O3, surface albedo, extraterrestrial
  flux, solar angles);
- the radiator cross sections and the radiators (gas, aerosol, NetCDF or host);
- the photolysis reactions, each with a cross section, a quantum yield, a
  scale and optional heating;
- the dose rates, with their weights precomputed;
- the O2 band settings;
- the workspace for every array a run needs.

The model checks dimensions and names when it is built, so a run cannot meet
an inconsistent state. Finally it builds the prepared plan
([Prepared Execution](Prepared-Execution)).

## The run pipeline

`tt_model_run(model, zenith, scale, &result, &error)` evaluates one column.
The generic sequence, which TUV-x's `core%run` also follows, is:

1. **Geometry**: ray paths through each layer for the solar zenith angle,
   pseudo-spherical, including twilight and night.
2. **O2 columns**: vertical and slant air columns, and O2 slant columns (from an
   O2 profile or a scaled air column), when the grid includes the O2 bands.
3. **Gas radiators**: each gas cross section at layer-midpoint temperatures,
   times the radiator's layer columns, gives its optical depth; air scatters,
   other gases absorb.
4. **O2 band optics**: Lyman-alpha and Schumann-Runge optical depths replace the
   O2 radiator's depths in those bins.
5. **Radiation**: radiators are mixed into total depth, single-scattering albedo
   and Legendre moments, then solved by Delta-Eddington or discrete ordinates,
   or taken from the host.
6. **Scale**: all six fields are multiplied by the radiation scale (TUV-x's
   Earth-Sun distance argument, applied as given).
7. **Actinic flux and irradiance**: physical spectra from the fields and the
   extraterrestrial flux.
8. **Reaction spectra**: each reaction's cross section and quantum yield at
   level temperatures and air densities, with O2 band cross sections where a
   reaction asks for them.
9. **Rates**: photolysis and heating integrate flux times cross section times
   yield over wavelength; dose integrates weighted irradiance.

Prepared execution performs the same steps with the same arithmetic, but skips
work that cannot change between columns.

## Array conventions

- Spectral arrays are `[wavelength][level]` (levels contiguous), with levels
  ascending in altitude; layer arrays are `[wavelength][layer]`.
- Rate arrays are `[rate][level]`; labels follow configuration order.
- The six radiation fields are dimensionless, normalized to unit
  extraterrestrial flux and multiplied by the requested scale. Actinic flux is
  in photons cm⁻² s⁻¹ and spectral irradiance in W m⁻², each integrated over its
  wavelength bin. Photolysis rates are in s⁻¹, heating rates in J s⁻¹ per
  molecule and dose rates in W m⁻² (weighted).

## Threading

A model is single threaded, and its results are overwritten by its next run.
Use one model per thread or MPI rank. Configuration documents and the data
catalogue can be shared. `tests/test_parallel.c` runs four models on threads
and checks 4,410,208 values bit for bit against serial runs, also under
ThreadSanitizer.
