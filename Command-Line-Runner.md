# Command-Line Runner

`turbotuv` runs a TUV-x configuration and writes every radiation field and
rate. It needs only the configuration file: the scientific data are compiled
in.

```text
Usage: turbotuv CONFIG [--output FILE.json | --netcdf FILE.nc]
                      [--zenith DEGREES] [--scale FACTOR]

Runs the configured time/solar profiles, or one supplied zenith angle.
JSON goes to stdout unless an output path is supplied. Scientific data
are compiled in; CONFIG may be an original TUV-x JSON or YAML file.
```

| Option | Meaning |
| --- | --- |
| `CONFIG` | a TUV-x JSON or YAML configuration |
| `--output FILE`, `-o FILE` | write JSON to `FILE` instead of standard output |
| `--netcdf FILE` | write NetCDF-4 instead (needs a build with `-DTURBOTUV_NETCDF_OUTPUT=ON`) |
| `--zenith DEGREES` | run one column at this solar zenith angle, 0–180 |
| `--scale FACTOR` | multiply the radiation fields by `FACTOR` |
| `--help`, `-h` | print the usage |
| `--version` | print `TurboTUV 0.1.0` |

## Modes

- **Time series (default).** The runner evaluates one column at every edge of
  the configured `time` grid (hours). It takes the zenith angle from the
  `solar zenith angle` profile (degrees) and the radiation scale from the
  `Earth-Sun distance` profile (AU). The three must have matching sizes. As
  in TUV-x, the fields are multiplied by the distance itself. Both examples
  define two times, 12:00 and 14:00 UTC on 21 March 2002, at 0° latitude and
  longitude.
- **One column.** With `--zenith`, the runner evaluates one column at that
  angle, with unit radiation scale and time 0.

`--scale` overrides the radiation scale in either mode.

```sh
turbotuv examples/tuv_5_4.json --output results.json
turbotuv examples/ts1_tsmlt.yml --zenith 30 --scale 1 > column.json
turbotuv examples/ts1_tsmlt.json --netcdf results.nc
```

## JSON output

The `TurboTUV-1` format, with doubles written to 17 significant digits so
that they round-trip exactly. For `ts1_tsmlt` at one zenith angle:

```text
format               "TurboTUV-1"
altitude_km          [121]          height grid edges
wavelength_nm        [102]          wavelength midpoints
wavelength_edges_nm  [103]
photolysis_labels    [73]           "jo2_a", "jo2_b", ...
heating_labels       [4]
dose_labels          [0]
steps                [1]            one entry per column:
  time_hours           0
  solar_zenith_angle   30
  radiation_scale      1
  temperature_K        [121]
  direct_flux          [102][121]   dimensionless, includes the scale
  down_flux            [102][121]
  up_flux              [102][121]
  direct_irradiance    [102][121]
  down_irradiance      [102][121]
  up_irradiance        [102][121]
  actinic_flux         [102][121]   photons cm-2 s-1 per bin
  spectral_irradiance  [102][121]   W m-2 per bin
  photolysis           [73][121]    s-1
  heating              [4][121]     J s-1
  dose                 [0]          W m-2, weighted
```

Spectral arrays are `[wavelength][level]` and rate arrays `[rate][level]`,
with levels ascending from the surface. Labels give the first index. An empty
rate collection is an empty array. A nonfinite value is an error, not a JSON
token.

## NetCDF output

NetCDF output uses the NetCDF C library in the runner only; the library itself
never depends on NetCDF. The file has:
- global attribute `format = "TurboTUV-1"`;
- dimensions `time` (unlimited), `vertical_level`, `wavelength` and
  `wavelength_edge`;
- coordinate variables `time` (hours), `solar zenith angle` (degrees),
  `Earth-Sun distance` (AU: the radiation scale used), `altitude` (km),
  `wavelength` and `wavelength edges` (nm), and `temperature` (K);
- the radiation variables `direct radiation`, `downward radiation`, `upward
  radiation`, `direct irradiance`, `downward irradiance` and `upward
  irradiance` (units `1`), `actinic flux` (photon cm-2 s-1) and `spectral
  irradiance` (W m-2), dimensioned `[time, wavelength, vertical_level]`;
- groups `photolysis` (s-1), `heating` (J s-1) and `dose` (W m-2), each with
  one `[time, vertical_level]` variable per rate.

Rate variable names replace `/` with `_`, as TUV-x's writer does, and keep the
exact label in a `label` attribute. A photolysis and a heating rate can share
a name because they are in separate groups. Radiation names match TUV-x's
output writer, but their units are marked dimensionless, which they are. Time
is the leading dimension; the Fortran writer places it last.

```sh
cmake -S . -B build/netcdf -DCMAKE_BUILD_TYPE=Release -DTURBOTUV_NETCDF_OUTPUT=ON
cmake --build build/netcdf -j
```

CMake finds NetCDF with pkg-config; set `PKG_CONFIG_PATH` for an installation
outside the default search path. Without the option, `--netcdf` fails with
`NetCDF output is disabled; configure TURBOTUV_NETCDF_OUTPUT=ON`.

## Output files and failures

- **Atomic replacement.** An output file is written to a temporary file
  beside it (`FILE.tmp.XXXXXX`). The temporary file is renamed over `FILE`
  only after every column has run and the file has closed. A failed run
  removes the temporary file and leaves any existing `FILE` untouched.
- **File mode.** The new file takes the mode of the file it replaces, or,
  for a new file, the mode the umask gives (not `mkstemp`'s 0600).
- **Incomplete output.** On standard output, a failed run leaves the JSON
  unterminated, so a partial document cannot be mistaken for a complete one.
- **Messages.** Errors go to standard error as `TurboTUV: message at line L,
  column C`, with the location when the error is in the configuration.

| Exit status | Meaning |
| ---: | --- |
| 0 | success |
| 1 | the configuration, model, run or output failed |
| 2 | invalid arguments, a nonnumeric or nonfinite number, or a zenith angle outside 0–180 |

## Validation

`tests/test_cli.py` runs the runner in fresh temporary directories without any
data files. It compares:
- JSON with YAML input, and JSON with NetCDF output;
- angle overrides and darkness;
- malformed arguments, atomic replacement, file modes and failed runs.

In a reference build, the same test also compares TurboTUV's output with the
NetCDF files the original TUV-x executable writes for the examples. That run
makes 980,172 numerical comparisons per toolchain, all bit-identical.
