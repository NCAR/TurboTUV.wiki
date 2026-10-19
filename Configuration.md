# Configuration

TurboTUV reads TUV-x 0.17.0 configurations unchanged, in JSON or YAML. This
page covers:
- how configurations are parsed;
- which sections a model needs;
- how TurboTUV validates them;
- how configuration paths select the compiled scientific data.

## Parsing

`tt_config_read_file(path, &config, &error)` or `tt_config_parse(text, length,
&config, &error)` reads one document into an immutable tree. The parser is
LibYAML 0.2.5, bundled under private symbol names so it cannot conflict with a
host's own LibYAML. It reads JSON as well as YAML.

- **One document.** A second document in the same text is an error.
- **Rejected input.** Duplicate mapping keys, non-scalar keys, cyclic aliases,
  and nesting deeper than 128 levels are errors. Non-cyclic YAML aliases are
  shared, not copied. Duplicate keys are found by sorting, so large mappings
  are checked in O(n log n).
- **Numbers.** Numbers are read with `.` as the decimal point whatever locale
  the host process has selected. Each decimal number is rewritten as digits
  and an exponent, which denotes the same value, before conversion. A host
  that sets a `,`-decimal locale therefore gets the same model, bit for bit;
  `tests/test_locale.c` checks this under `de_DE.UTF-8`.
- **Errors.** Every failure fills a `tt_error` with a message and the
  one-based line and column of the offending node, when available.
- **Ownership.** Node handles (`tt_config_node`) are valid until
  `tt_config_destroy`. A model copies everything it needs, so the document can
  be destroyed right after `tt_model_create`.

The node API is public: `tt_config_type`, `tt_config_size`, `tt_config_get`,
`tt_config_at`, `tt_config_key`, `tt_config_string`, `tt_config_number`,
`tt_config_integer`, `tt_config_boolean` and `tt_config_location`. A host can
use it to inspect a configuration or to read sections of its own.

## Validation

Configurations are checked as TUV-x's `config%validate` checks them. A section
must contain its constructor's required keys and no keys other than those the
constructor accepts. Keys beginning with `__` are comments and are ignored
everywhere; both examples carry a `__description`. A misspelled key is an
error, `Unknown configuration key '...'`, reported at its line and column.
Before the 2026-10-19 review such a key was silently ignored, so the default
value was used instead.

Validation covers exactly the constructors TUV-x validates. Constructors
TUV-x leaves unchecked, such as most specialized quantum yields, accept any
keys, as they do in TUV-x. Every configuration TUV-x accepts is accepted
unchanged.

## Model sections

| Key | Required | Contents |
| --- | --- | --- |
| `grids` | yes | list of grids |
| `profiles` | yes | list of profiles |
| `radiative transfer` | yes | `cross sections`, `radiators`, `solver` |
| `O2 absorption` | yes | O2 band settings |
| `photolysis` | no | `reactions` |
| `dose rates` | no | `rates` |
| `enable diagnostics` | no | accepted for compatibility; TurboTUV writes no diagnostic files |

### Grids

Every grid has a `name`, `units` and `type`. A model needs a `height` grid in
`km` and a `wavelength` grid in `nm`. The runner also uses an optional `time`
grid in `hours`. Names and units are matched exactly.

| Type | Keys |
| --- | --- |
| `equal interval` | `begins at`, `ends at`, `cell delta` |
| `from config file` | `values` (the edges) |
| `from csv file` | `file path` (a compiled grid file) |

```json
"grids": [
  { "name": "height", "type": "equal interval", "units": "km",
    "begins at": 0.0, "ends at": 120.0, "cell delta": 1.0 },
  { "name": "wavelength", "type": "from csv file", "units": "nm",
    "file path": "data/grids/wavelength/combined.grid" },
  { "name": "time", "type": "from config file", "units": "hours",
    "values": [ 12.0, 14.0 ] }
]
```

### Profiles

Every profile has a `name`, `units` and `type`. Each type is built on a fixed
grid:
- the gas profiles on the `height` grid (km);
- the solar-position profiles on the `time` grid (hours);
- the extraterrestrial flux on the `wavelength` grid (nm).

The two generic types name their grid, as `grid: {name: ..., units: ...}`.

| Type | Required keys | Optional keys | Values |
| --- | --- | --- | --- |
| `air` | `file path` | | log-interpolated densities from a compiled atmosphere file |
| `O2` | `file path` | `interpolator`, `scale height` | 0.2095 times the air density |
| `O3` | `file path` | `interpolator`, `scale height`, `reference column` | extended upward in 1-km steps, optionally rescaled to a column in Dobson units |
| `from config file` | `grid` | `values`, `uniform value`, `scale height` | given values, for example temperature or surface albedo |
| `from csv file` | `file path`, `grid` | `interpolator`, `scale height` | interpolated from a compiled table |
| `solar zenith angle` | `year`, `month`, `day`, `longitude`, `latitude` | `time zone` | at each time edge |
| `Earth-Sun distance` | `year`, `month`, `day` | `time zone` | at each time edge |
| `extraterrestrial flux` | `file path`, `interpolator` (parallel lists) | `enable diagnostics` | up to four solar spectra, spliced at 150.01, 200.07 and 1000.99 nm |

The model then looks up these profiles by name and units:

| Profile | Units | Grid | Needed |
| --- | --- | --- | --- |
| `temperature` | `K` | height | always |
| `air` | `molecule cm-3` | height | always |
| `surface albedo` | `none` | wavelength | unless the solver is `from host` |
| `extraterrestrial flux` | `photon cm-2 s-1` | wavelength | for photolysis and dose rates; without it, actinic flux and irradiance are zero |
| `O2` | `molecule cm-3` | height | when the wavelength grid includes an O2 band and `O2 estimate` is absent |
| `solar zenith angle`, `Earth-Sun distance` | `degrees`, `AU` | time | by the runner when `--zenith` is not given |

Defaults:
- scale heights: 8.01 km for air and O2, 4.5 km for O3;
- O3 reference column: 300 DU. A reference column of 1 disables the
  rescaling, as in TUV-x.

The solar profiles keep TUV-x's opposite time-zone signs: zenith angles use
time + time zone, distances use time − time zone.

### Radiative transfer

From `examples/tuv_5_4.json` (abridged):

```json
"radiative transfer": {
  "solver": { "type": "delta eddington" },
  "cross sections": [
    { "name": "air", "type": "air" },
    { "name": "O3", "type": "O3",
      "netcdf files": [ { "file path": "data/cross_sections/O3_1.nc" }, ... ] },
    { "name": "O2", "type": "base",
      "netcdf files": [ { "file path": "data/cross_sections/O2_1.nc",
                          "lower extrapolation": { "type": "boundary" } } ] }
  ],
  "radiators": [
    { "name": "air", "type": "base", "treat as air": true, "cross section": "air",
      "vertical profile": "air", "vertical profile units": "molecule cm-3" },
    { "name": "O3", "type": "base", "cross section": "O3",
      "vertical profile": "O3", "vertical profile units": "molecule cm-3" },
    { "name": "aerosols", "type": "aerosol", "optical depths": [ 0.24, 0.106, ... ],
      "single scattering albedo": 0.99, "asymmetry factor": 0.61,
      "550 nm optical depth": 0.235 }
  ]
}
```

| Solver `type` | Keys | Notes |
| --- | --- | --- |
| `delta eddington` | | used by both examples |
| `discrete ordinate` | `number of streams` | even, 2 through 32 |
| `from host` | | the host supplies the six fields with `tt_model_set_radiation`; no surface albedo is needed |

| Radiator `type` | Required keys | Optional keys | Behavior |
| --- | --- | --- | --- |
| `base` | `name`, `cross section`, `vertical profile`, `vertical profile units` | `treat as air`, `enable diagnostics` | gas: optical depth is the cross section at layer midpoints times the layer column; air scatters, other gases absorb |
| `aerosol` | `name`, `optical depths`, `single scattering albedo`, `asymmetry factor` | `550 nm optical depth`, `enable diagnostics` | optical depths sampled every 1 km from the surface; material above the model top folds into the top layer; column normalized to the 550 nm depth, which defaults to 0 as in TUV-x |
| `from netcdf file` | `name`, `file path` | | optical depth, albedo and asymmetry from a compiled dataset |

A radiator's `cross section` names an entry of `cross sections`. The radiator
named `O2` receives the O2 band optical depths. TUV-x's aerosol constructor
reads an `Alpha` exponent, but its validation does not accept the key. The
exponent is therefore always 1, in both implementations.

### O2 absorption

When the wavelength grid includes the Lyman-alpha bin or the Schumann-Runge
bands, the model applies the O2 band corrections. The O2 slant column comes
from the `O2` profile. Alternatively, `"O2 estimate": {"scale factor": s}`
(s > 0) scales the air column instead. The `cross section parameters file`
(default `data/cross_sections/O2_parameters.txt`) must name the compiled
coefficients; any other file is rejected rather than ignored.

### Photolysis and dose rates

A reaction from `examples/ts1_tsmlt.json`, with O2 band cross sections, band
overrides and heating:

```json
{
  "name": "jo2_a",
  "__reaction": "O2 + hv -> O + O1D",
  "cross section": {
    "type": "base",
    "apply O2 bands": true,
    "netcdf files": [ { "file path": "data/cross_sections/O2_1.nc",
                        "lower extrapolation": { "type": "boundary" },
                        "interpolator": { "type": "fractional target" } } ]
  },
  "quantum yield": {
    "type": "base",
    "constant value": 0,
    "override bands": [ { "band": "lyman-alpha", "value": 0.53 },
                        { "band": "schumann-runge continuum", "value": 1.0 } ]
  },
  "heating": { "energy term": 175.05 }
}
```

A reaction requires `name`, `cross section` and `quantum yield`, and accepts
`scaling factor` (default 1) and `heating`. A heating rate needs a positive
`energy term`, the energy threshold as a wavelength in nm. Heating rates form
their own collection, in reaction order.

Dose rates from `examples/tuv_5_4.json`:

```json
"dose rates": { "rates": [
  { "name": "RB Meter, model 501",
    "weights": { "type": "base",
                 "netcdf files": [ "data/spectral_weights/RB-Meter,model_501_spectral_wght_1.nc" ],
                 "lower extrapolation": { "type": "boundary" } } },
  { "name": "UV-A, 315-400 nm",
    "weights": { "type": "Notch Filter",
                 "notch filter begin": 315.0, "notch filter end": 400.0 } }
] }
```

A dose rate requires `name` and `weights`. Rate labels and their order follow
the configuration.

## Spectrum configurations

A cross section, quantum yield or spectral weight is selected by its `type`;
[Scientific Components](Scientific-Components) lists every type. Each kind
then reads its own keys:

- **Base cross sections** (`base`, and `SO2`, which TUV-x builds the same
  way):
  - they accept `netcdf files`, `merge data`, `override bands`,
    `apply O2 bands`, `data` (point values with a default) and `name`;
  - each file entry accepts `file path`, `interpolator`, `lower
    extrapolation`, `upper extrapolation`, `zero below` and `zero above`;
  - as in TUV-x, only base cross sections accept merged files and point data.
- **Specialized cross sections**:
  - most read `netcdf files`, plus `lower extrapolation` and `upper
    extrapolation`;
  - the analytic kinds take only `type` and `name`: `air` (Rayleigh), Cl2,
    HOBr, N2O, the two nitroxy nitrates and t-butyl nitrate;
  - `O3 JPL06` reads its base, low-temperature and high-temperature files.
- **Temperature-based cross sections** (`temperature based`) read a
  `parameterization`, with an optional `netcdf file` (the base cross section)
  and `parameterization wavelength grid`. The parameterization `type` is one
  of:
  - absent: the exponential polynomial, with `AA`, `BB`, `lp`, `base
    temperature`, `base wavelength` and `logarithm`;
  - `TAYLOR_SERIES`, with a `netcdf file` of coefficients and a `base
    temperature`;
  - `BURKHOLDER`, with a `netcdf file`, `A` and `B`;
  - `HARWOOD`, with `aa`, `bb`, `base temperature`, `base wavelength` and
    `logarithm`.

  All four accept `minimum wavelength`, `maximum wavelength` and inclusive
  `temperature ranges`. Each range has an optional `minimum`, `maximum` and
  `fixed value`.
- **Quantum yields**:
  - base yields accept `netcdf files`, `constant value`, `override bands` and
    the extrapolations;
  - the acetone yield accepts its temperature limits, `branch` and
    wavelength values;
  - `H2SO4 Mills` needs its collision parameters, and `Taylor series` its
    `coefficients`.
- **Spectral weights**: base weights read `netcdf files`, the notch filter its
  `notch filter begin` and `notch filter end`, the Gaussian its `centroid`.
- **Extrapolation** is `{"type": "boundary"}` or `{"type": "constant",
  "value": v}`.
- **Interpolators** are `linear`, `conserving` (the default), `fractional
  source` or `fractional target`. The last two accept `fold in`.
- **Override bands** set a spectrum to `value` in a `band`: `lyman-alpha`,
  `schumann-runge` or `schumann-runge continuum`. Quantum yields also accept
  `range`, with `minimum wavelength` and `maximum wavelength`.

## Compiled data

All 190 data files of TUV-x 0.17.0 (revision `ebe5006`) are compiled into the
library:

| Directory | Files | Contents |
| --- | ---: | --- |
| `data/cross_sections` | 148 | cross sections, temperature tables and parameterizations, O2 band coefficients |
| `data/quantum_yields` | 14 | quantum yields |
| `data/spectral_weights` | 11 | biological and instrumental weights |
| `data/profiles` | 10 | six atmosphere profiles, four solar spectra |
| `data/grids` | 5 | wavelength grids |
| `data` | 2 | the photolysis and dose rate catalogues |

The 172 NetCDF files are stored as exact hexadecimal doubles, with their
shapes and attributes. The 18 text files keep their original bytes: grids,
atmosphere profiles and solar spectra, which are parsed when a model is
built, and the O2 parameters and the two rate catalogues. The O2
coefficients themselves are also compiled as numbers. `data/manifest.json`
records each file's SHA-256 and the upstream revision.

Paths in a configuration, such as `data/cross_sections/O3_1.nc`, are
catalogue keys. The library never opens a data file; only the configuration
is read at run time.

`tt_dataset_count`, `tt_dataset_at`, `tt_dataset_find` and
`tt_dataset_variable` expose the catalogue. To supply other data, pass a
`tt_data_source` whose `resolve` callback returns a `tt_dataset` for a path:
- it replaces the built-in lookup for that model, and can call
  `tt_dataset_find` to fall back to it;
- the data need to stay alive only while the model is built.

The test suite uses a resolver to build models from TUV-x's 110 test-input
datasets, which are compiled into a separate test-only library. To regenerate
the catalogue from new files, see [Development](Development).

## Examples

`examples/` holds TUV-x's two example configurations, in JSON and YAML, byte
for byte as upstream:

| Example | Grids | Rates | Spectra |
| --- | --- | --- | --- |
| `tuv_5_4` | 121 height levels (0–120 km), 156 wavelength bins, 2 times | 109 photolysis, 28 dose | 67 base and 42 specialized cross sections; 90 base and 19 specialized yields |
| `ts1_tsmlt` | 121 height levels, 102 wavelength bins, 2 times | 73 photolysis, 4 of them with heating | 37 base, 20 temperature-based and 16 specialized cross sections; 58 base and 15 specialized yields |

Both use Delta-Eddington transfer, an O2 profile with the O2 band
corrections, and air, O2, O3 and aerosol radiators.
