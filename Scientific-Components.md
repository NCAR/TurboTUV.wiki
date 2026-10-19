# Scientific Components

This page describes the physics TurboTUV implements and where each part lives.
Every component is a translation of TUV-x 0.17.0, with the same equations,
constants and order of operations. Each is a public function in
`include/turbotuv.h`, so it can be called and tested on its own. Units are
TUV-x's: nm, km, K, and molecules cm⁻³.

## Grids and profiles

`tt_grid` (`src/grid.c`) holds `cells`, `edges`, `midpoints` and `widths`.
Grids come from explicit edges, from an equal interval, or from a compiled
grid file, and must be strictly increasing.

`tt_profile` (`src/profiles.c`) holds a quantity on a grid:

| Field | Size | Meaning |
| --- | --- | --- |
| `edges` | cells + 1 | values at the grid edges (levels) |
| `midpoints` | cells | values at the layer midpoints |
| `differences` | cells | edge differences |
| `columns` | cells | layer columns, the last including the column above the top |
| `extended_columns` | cells + 1 | layer columns, with the column above the top kept separately |
| `burden` | cells | column from each layer to the top |

Layer columns follow TUV-x's formulas. For the gas profiles the layer width
is converted from km to cm (× 10⁵):
- air and O2: the width times the geometric mean of the edge densities;
- O3: the width times the midpoint density;
- linear profiles: the midpoint times the width, times a configurable length
  conversion (default 1).

Profile kinds:
- **Air and O2** from samples: interpolate log(density), extend the last
  sample by 0.001 km; O2 is 0.2095 of air. Default scale height 8.01 km.
- **O3**: extend upward in 1-km steps with a scale height (default 4.5 km),
  interpolate, and optionally rescale to a reference column (default 300 DU;
  1 disables it).
- **Linear**: values given or interpolated, for example temperature or surface
  albedo.
- **Solar zenith angle and Earth-Sun distance** (`tt_solar_profiles`): from
  the date, time grid, time zone, latitude and longitude. The calendar
  covers 1950–2050, as in TUV-x. Zenith angles use time + time zone and
  distances time − time zone, TUV-x's two conventions, preserved.
- **Extraterrestrial flux** (`tt_extraterrestrial_flux`, `src/solar_flux.c`):
  up to four compiled solar spectra, spliced at 150.01, 200.07 and 1000.99 nm
  and integrated over each wavelength bin, in photons cm⁻² s⁻¹.

## Interpolation

`tt_interpolate` (`src/numerics.c`) implements TUV-x's four interpolators:

| Method | Output | Notes |
| --- | --- | --- |
| linear | a value at each target point | zero outside `[x[0], x[n-1])`, including the last source point, as in TUV-x |
| conserving | the average of the piecewise-linear source over each target bin | preserves the integral; the source must cover the target |
| fractional source | the overlapping fraction of each source bin, summed | source values are bin totals, which are conserved |
| fractional target | the overlap-weighted average of the source bin values | source values are bin densities |

The two fractional methods accept TUV-x's historical overhang convention
(`fold in`): material above the last target edge is added to the last bin,
with TUV-x's mixed bin-total and density arithmetic. Aerosol profiles use it.

## Cross sections

`tt_cross_section` (`src/spectra.c`) evaluates a cross section in cm² on a
wavelength grid at a set of temperatures. Its inputs are tables regridded
from the compiled data (see [Preparing spectra](#preparing-spectra)).

| Configuration `type` | C kind | Uses temperature |
| --- | --- | :---: |
| `base`, `SO2` | `TT_CS_BASE` | |
| `CH3COCH3+hv->CH3CO+CH3` | `TT_CS_ACETONE` | ✓ |
| `CCl4+hv->Products` | `TT_CS_CCL4` | ✓ |
| `CCl3F+hv->Products` | `TT_CS_CFC11` | ✓ |
| `CH2O` | `TT_CS_CH2O` | ✓ |
| `CH3ONO2+hv->CH3O+NO2` | `TT_CS_CH3ONO2` | ✓ |
| `CHBr3+hv->Products` | `TT_CS_CHBR3` | ✓ |
| `CHCl3+hv->Products` | `TT_CS_CHCL3` | ✓ |
| `Cl2+hv->Cl+Cl` | `TT_CS_CL2` | ✓ |
| `ClONO2` | `TT_CS_CLONO2` | ✓ |
| `H2O2+hv->OH+OH` | `TT_CS_H2O2` | ✓ |
| `HCFC+hv->Products` | `TT_CS_HCFC` | ✓ |
| `HNO3+hv->OH+NO2` | `TT_CS_HNO3` | ✓ |
| `HOBr+hv->OH+Br` | `TT_CS_HOBR` | |
| `N2O+hv->N2+O(1D)` | `TT_CS_N2O` | ✓ |
| `N2O5+hv->NO2+NO3` | `TT_CS_N2O5` | ✓ |
| `CH3COCH2(ONO2)+hv->CH3COCH2(O.)+NO2` | `TT_CS_NITROXY_ACETONE` | |
| `CH2(OH)CH2(ONO2)+hv->CH2(OH)CH2(O.)+NO2` | `TT_CS_NITROXY_ETHANOL` | |
| `NO2 tint` | `TT_CS_NO2` | ✓ |
| `O3 JPL06` | `TT_CS_O3_JPL06` | ✓ |
| `O3` | `TT_CS_O3` | ✓ |
| `OClO+hv->Products` | `TT_CS_OCLO` | ✓ |
| `air` | `TT_CS_RAYLEIGH` | |
| `RONO2` | `TT_CS_RONO2` | ✓ |
| `t_butyl_nitrate+hv->Products` | `TT_CS_T_BUTYL_NITRATE` | |
| `tint` | `TT_CS_TINT` | ✓ |
| `temperature based` | parameterized, below | ✓ |

Temperature-dependent kinds reject a nonpositive or nonfinite temperature.
The others ignore temperature, as in TUV-x, so a 0 K level does not stop
them. The Rayleigh cross section of air is analytic. The O3 constructor
replaces the warm Hartley-Huggins column, as TUV-x does.

### Temperature parameterizations

`tt_temperature_apply` and `tt_temperature_cross_section`
(`src/temperature.c`) implement the four parameterizations. Each is applied
on a slice of the parameterization's own wavelength grid. A temperature
first selects inclusive ranges: a range either passes T through or
substitutes its fixed value. Overlapping exponential ranges add; the other
kinds take the last matching range. With t = T − T₀:

| Parameterization | Cross section |
| --- | --- |
| exponential polynomial | σ(λ) += base^(Σⱼ (Aⱼ + t·Bⱼ)(λ − λ₀)^pⱼ), base 10 or e; optionally t → −t |
| `TAYLOR_SERIES` | σ(λ) = σ₀(λ) (1 + Σⱼ aⱼ(λ) tʲ) |
| `BURKHOLDER` | q = 1 + exp(A / (B·t)); σ = (a/q + b(1 − 1/q)) × 10⁻²⁰ |
| `HARWOOD` | σ = 10^(a + b/t) |

At each level, the parameterized spectrum is padded with zeros at four points,
as in TUV-x, and regridded onto the model's wavelength grid by conserving
interpolation. The padding offset is TUV-x's default-REAL literal 1e-5,
converted from single precision exactly as the Fortran converts it.

## Quantum yields

`tt_quantum_yield` (`src/yields.c`) evaluates a dimensionless yield at each
wavelength and level.

| Configuration `type` | C kind | Uses T | Uses air density |
| --- | --- | :---: | :---: |
| `base` | `TT_QY_BASE` | | |
| `tint` | `TT_QY_TINT` | ✓ | |
| `NO2 tint` | `TT_QY_NO2` | ✓ | |
| `O3+hv->O2+O(1D)` | `TT_QY_O3_O1D` | ✓ | |
| `O3+hv->O2+O(3P)` | `TT_QY_O3_O3P` | ✓ | |
| `HO2` | `TT_QY_HO2` | | |
| `NO3-_(aq)+hv->NO2(aq)+O-` | `TT_QY_NO3_AQ` | ✓ | |
| `CH2O` | `TT_QY_CH2O` | ✓ | ✓ |
| `CH3CHO+hv->CH3+HCO` | `TT_QY_CH3CHO` | | ✓ |
| `C2H5CHO` | `TT_QY_C2H5CHO` | | ✓ |
| `CH2CHCHO+hv->Products` | `TT_QY_CH2CHCHO` | | ✓ |
| `MVK+hv->Products` | `TT_QY_MVK` | | ✓ |
| `CH3COCH3+hv->CH3CO+CH3` | `TT_QY_ACETONE` | ✓ | ✓ |
| `CH3COCH2CH3+hv->CH3CO+CH2CH3` | `TT_QY_MEK` | | ✓ |
| `CH3COCHO+hv->CH3CO+HCO` | `TT_QY_CH3COCHO` | | ✓ |
| `ClO+hv->Cl+O(1D)` | `TT_QY_CLO_O1D` | | |
| `ClO+hv->Cl+O(3P)` | `TT_QY_CLO_O3P` | | |
| `ClONO2+hv->Cl+NO3` | `TT_QY_CLONO2_CL` | | |
| `ClONO2+hv->ClO+NO2` | `TT_QY_CLONO2_CLO` | | |
| `H2SO4 Mills` | `TT_QY_H2SO4` | ✓ | ✓ |
| `Taylor series` | `TT_QY_TAYLOR` | | |

- The acetone yield covers all of TUV-x's branches: CO, CH3CO or both.
- `H2SO4 Mills` computes a collisional-quenching yield at its parameterized
  wavelengths from the collision interval and the molecular diameter and
  weight. It uses the base table elsewhere and 1 at the top level.
- `Taylor series` evaluates a polynomial in wavelength inside its range,
  clamped to [0, 1]. Quantum-yield tables are padded at their upper
boundary following TUV-x's convention, which differs from the cross sections'.

## Spectral weights

`tt_spectral_weight` (`src/weights.c`) gives the dose-rate weights:

| Configuration `type` | C kind |
| --- | --- |
| `base` | `TT_WEIGHT_BASE` (tabulated) |
| `Notch Filter` | `TT_WEIGHT_NOTCH` |
| `Gaussian` | `TT_WEIGHT_GAUSSIAN` |
| `Eppley UV Photometer` | `TT_WEIGHT_EPPLEY` (tabulated) |
| `PAR, 400-700 nm, umol m-2 s-1` | `TT_WEIGHT_PAR` |
| `Exponential decay, 14 nm/10` | `TT_WEIGHT_EXPONENTIAL` |
| `SCUP-mice (de Gruijl et al., 1993)` | `TT_WEIGHT_SCUP` |
| `Standard human erythema (Webb et al., 2011)` | `TT_WEIGHT_ERYTHEMA` |
| `UV index (WMO, 1994; Webb et al., 2011)` | `TT_WEIGHT_UV_INDEX` |
| `Phytoplankton (Boucher et al., 1994)` | `TT_WEIGHT_PHYTOPLANKTON` |
| `Plant damage (Caldwell, 1971)` | `TT_WEIGHT_PLANT` |
| `Plant damage,Flint&Caldwell,2003,orig.` | `TT_WEIGHT_PLANT_FLINT` |
| `Plant damage,Flint&Caldwell,2003,ext390` | `TT_WEIGHT_PLANT_FLINT_EXT` |

Weights depend only on wavelength. A model computes them once, when it is
built.

## Preparing spectra

`tt_spectrum_create` (`src/spectrum.c`, `src/spectrum_temperature.c`) turns a
spectrum's configuration into an object that owns everything needed to
evaluate it on the model's wavelength grid. The compiled tables are regridded
once, with TUV-x's conventions:
- four padding points around each table;
- lower and upper extrapolation (zero, boundary value or a constant);
- the chosen interpolator;
- `zero below` and `zero above` limits;
- merged files and point data for base cross sections;
- band overrides for Lyman-alpha, the Schumann-Runge bands and continuum, or
  a wavelength range.

`tt_spectrum_calculate` then evaluates the kind's formula at each level's
temperature and air density. Prepared spectra are immutable and can be
evaluated by several threads at once. In a model, the
[prepared plan](Prepared-Execution) goes further: it evaluates only the
wavelengths whose values can change.

## Optical properties

In `src/optics.c`:
- **Gas radiators** (`tt_gas_optics`): optical depth is the layer column times
  the cross section at layer-midpoint temperatures. Air is a pure scatterer
  (single-scattering albedo 1); other gases absorb (albedo 0). Asymmetry is
  zero.
- **Aerosols** (`tt_aerosol_optics`):
  - optical-depth samples on a 1-km grid from the surface are distributed to
    the model layers by fractional-source interpolation with fold-in;
  - albedo and asymmetry are depth-weighted;
  - the column is normalized to the configured 550 nm depth and scaled with
    wavelength as (550/λ)^α, α = 1;
  - a single sample defines a uniform layer depth. The TUV-x constructor
    leaves that case undefined.
- **Compiled radiators** (`tt_radiator_from_dataset`): optical depth, albedo
  and asymmetry read from a dataset of the right shape.

**Mixing** (`tt_mix_radiators`, `src/radiation.c`) combines the radiators of
each layer and wavelength:
- total depth is scattering plus absorption, each floored at 10⁻³⁶;
- the single-scattering albedo is scattering over total;
- the Legendre moments are scattering-weighted: gᵐ for each radiator, and
  0.1 in the second moment for air (Rayleigh).

For discrete ordinates, the albedo is clamped to [10⁻⁷, 1 − 10⁻⁷] and the
depth to at least 10⁻⁷, as in TUV-x.

## Geometry

`tt_spherical_geometry` (`src/geometry.c`) traces the solar beam through
spherical shells, with an Earth radius of 6,371 km. It returns, for each
level, the number of layers the beam crosses (`nid`, −1 when the level is in
the Earth's shadow) and the path length through each layer per unit height
(`dsdh`). Zenith angles run from 0 to 180°. Beyond 90°, the beam passes a
tangent point (twilight) or the level is dark (night).

`tt_air_mass` integrates vertical and slant columns along those paths. Both
solvers and the O2 bands use this geometry.

## Radiative transfer

Both solvers return six dimensionless fields at every level and wavelength,
normalized to unit extraterrestrial flux: direct, downward and upward
actinic-flux components, and the corresponding irradiances.

- **Delta-Eddington** (`tt_delta_eddington`, `src/radiation.c`): the
  two-stream delta-Eddington approximation, with the pseudo-spherical slant
  optical depths of the direct beam and a Lambertian surface. Each wavelength
  is solved as a tridiagonal system over the layers (`tt_tridiagonal`). The
  boundary conditions and layer order are TUV-x's: layer work descends from
  the top of the atmosphere.
- **Discrete ordinates** (`tt_discrete_ordinates`, `src/discrete.c`,
  `src/discrete_eigen.c`, `src/discrete_quadrature.c`): pseudo-spherical,
  delta-M discrete ordinates with a Lambertian surface and 2 to 32 streams
  (even). It is specialized to TUV-x's fixed choices: no thermal emission, and
  azimuth-averaged fluxes only. The parts are:
  - an eigen solver for real eigenproblems;
  - Gauss quadrature and Legendre polynomials;
  - LINPACK-style band LU factorization with a condition estimate (`tt_lu_factor`,
    `tt_lu_solve`, `src/linalg.c`).

  When a layer's beam solution is unstable (reciprocal condition below
  10⁻⁷), TUV-x changes the single-scattering albedo in steps of 10⁻⁷, both
  downward and upward, and keeps the smaller change that gives a stable
  solution. The C solver performs the same search. TUV-x's loop is unbounded;
  the C loop stops after 20,000,002 steps, enough to cover the whole albedo
  range in both directions. One scratch object is reused for all layers and
  wavelengths.
- **From host**: the host supplies the six fields (`tt_model_set_radiation`),
  and the rate pipeline uses them unchanged.

## O2 bands

`tt_oxygen_band_grid` and `tt_oxygen_optics` (`src/oxygen.c`) apply TUV-x's
parameterizations for the Lyman-alpha line (121.4–121.9 nm) and the 17
Schumann-Runge bands (175.4–206.2 nm). O2 absorption there varies too finely
with wavelength to resolve on the model's bins. TUV-x therefore
parameterizes the effective O2 optical depth and cross section of each bin
as functions of the slant O2 column and temperature. The parameterization's
680 Chebyshev coefficients, from `data/cross_sections/O2_parameters.txt`,
are compiled into the library. The grid detector rejects a wavelength grid whose
edges cut a band it spans.

In a model, the band optics replace the depths of the radiator named `O2`. They
also replace the cross section of each reaction marked `apply O2 bands`. When
every slant column lies below the tabulated range, TUV-x reads outside its
array; TurboTUV defines that limit with TUV-x's tabulated values.

## Actinic flux, irradiance and rates

`src/rates.c`, with F₀(λ) the extraterrestrial flux integrated over each bin:

| Quantity | Formula | Units |
| --- | --- | --- |
| actinic flux | F = max(0, (f_direct + f_down + f_up) · F₀) | photons cm⁻² s⁻¹ per bin |
| spectral irradiance | E = max(0, (e_direct + e_down + e_up) · F₀ · hc / (λ · 10⁻¹³)) | W m⁻² per bin |
| photolysis | J = s · Σ_λ F · (σ · φ) | s⁻¹ |
| heating | H = s · Σ_λ F · (ε(λ) · (σ · φ)), ε = max(0, hc (1/λ − 1/λ_t)) | J s⁻¹ per molecule |
| dose | D = Σ_λ E · w | W m⁻², weighted |

- s is the reaction's scaling factor, and λ_t its heating threshold.
- Sums run over wavelength in ascending order, separately for each level.
  This is TUV-x's summation order, preserved so that the rounding is
  identical.
- h is TUV-x's value of Planck's constant, 6.626068 × 10⁻³⁴ J s, not the
  2019 SI value. A change of constants therefore cannot silently change the
  rates.
