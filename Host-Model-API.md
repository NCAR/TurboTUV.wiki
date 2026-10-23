# Host Model API

A host model (a chemistry-climate model, a column model, a retrieval) builds
one TurboTUV model from a configuration. It then evaluates many columns,
updating the atmospheric state before each run. Everything below is declared
in `include/turbotuv_model.h`.

## Lifecycle

```c
tt_status tt_model_create(tt_config_node config, const tt_data_source *source,
                          tt_model **out, tt_error *error);
tt_status tt_model_create_with_inputs(tt_config_node config, const tt_data_source *source,
                                      const tt_model_inputs *inputs, tt_model **out,
                                      tt_error *error);
tt_status tt_model_run(tt_model *model, double zenith, double radiation_scale,
                       const tt_model_result **out, tt_error *error);
void tt_model_destroy(tt_model *model);
```

- `source` may be `NULL` for the built-in data catalogue (see
  [Configuration](Configuration#compiled-data)).
- Construction copies everything it needs. The configuration document, the
  data source and all host input arrays may be released afterwards.
- On failure, `*out` is unchanged, and `error` holds a message and the
  configuration line and column.
- `tt_model_run` evaluates one column at the solar zenith angle `zenith` (in
  degrees; twilight and night are valid). All six radiation fields are
  multiplied by `radiation_scale`, as TUV-x multiplies them by its Earth-Sun
  distance argument. Pass the configured distance to reproduce TUV-x, or 1
  for unscaled fields.

## Results

```c
typedef struct {
    tt_radiation radiation;                            /* six fields, [wavelength][level] */
    const double *actinic_flux, *spectral_irradiance;  /* [wavelength][level] */
    const double *photolysis, *heating, *dose;         /* [rate][level] */
} tt_model_result;
```

| Field | Units |
| --- | --- |
| `radiation.direct_flux`, `down_flux`, `up_flux` | dimensionless, relative to the extraterrestrial flux, times the radiation scale |
| `radiation.direct_irradiance`, `down_irradiance`, `up_irradiance` | dimensionless, as above |
| `actinic_flux` | photons cm⁻² s⁻¹, integrated over each wavelength bin |
| `spectral_irradiance` | W m⁻², integrated over each wavelength bin |
| `photolysis` | s⁻¹ |
| `heating` | J s⁻¹ per molecule |
| `dose` | W m⁻², weighted |

`tt_model_shape(model)` gives the dimensions (`levels`, `wavelengths`,
`photolysis`, `heating`, `dose`). Levels ascend from the surface. Rate `r` at
level `k` is `result->photolysis[r * levels + k]`. The result arrays belong to
the model and are overwritten by its next run. Without an `extraterrestrial
flux` profile, which a model without rates may omit, actinic flux and
irradiance are zero.

Views into the model stay valid, at the same addresses, until it is destroyed:

```c
const tt_grid *tt_model_grid(const tt_model *, const char *name, const char *units);
const tt_profile *tt_model_profile(const tt_model *, const char *name, const char *units);
const tt_radiator *tt_model_radiator(const tt_model *, const char *name);
const char *tt_model_rate_name(const tt_model *, tt_rate_kind kind, size_t index);
```

## Updating a column

Updates change the model's state for subsequent runs. They copy their inputs,
keep dimensions and view addresses, and check every value before changing
anything. A rejected update leaves the model as it was.

| Function | Changes |
| --- | --- |
| `tt_model_update_grid(model, name, units, cells, edges, midpoints)` | grid edges and, optionally, midpoints (otherwise edge averages). The wavelength grid cannot change: spectra are prepared on it. |
| `tt_model_update_profile(model, name, units, cells, edges, midpoints, columns, scale_height, top_column)` | profile values at the edges and, optionally, midpoints, layer columns and the column above the model top |
| `tt_model_set_radiator(model, radiator)` | replaces a radiator's optical depth, single-scattering albedo and asymmetry for subsequent runs. Optical depth is required; omitted albedo and asymmetry become zero. Values must be finite, with depth ≥ 0, albedo in [0, 1] and \|g\| ≤ 1. |
| `tt_model_set_radiation(model, radiation)` | with the `from host` solver, the six radiation fields. The three fluxes are required; omitted irradiances are zero. |

Profile updates follow `tt_profile_update`:
- `edges` (cells + 1 values) are required;
- `midpoints = NULL` uses edge averages;
- `columns = NULL` keeps the previous layer columns, burden and top column;
- with new `columns`, the column above the model top is `*top_column` if
  given, or `edges[cells] × scale_height × 10⁵` if a scale height (km) is
  given, and otherwise zero. As in TUV-x, the top column is added to the
  highest layer and also kept separately.

A height update does not resample profiles or radiators that were built on
the old heights. The host updates every quantity that changes, for example
temperature, air, O2 and O3, together with the heights.

How the profiles enter a run:
- `temperature` sets the reaction spectra and O2 bands at the levels, and the
  radiator cross sections at the layer midpoints;
- `air` gives the densities the spectra use (pressure-dependent quantum
  yields) and the slant air columns of the O2 bands;
- each gas radiator takes its layer columns from the profile it names as
  `vertical profile` (in the examples: air, O2 and O3);
- the `O2` profile's columns, including the column above the top, give the
  O2 band slant columns, unless `O2 estimate` scales the air column instead;
- `surface albedo` has one value per wavelength.

Any configured profile can be updated by name and units.

## Example

The following two functions compile against the library. They were tested
with `examples/tuv_5_4.json`, with its `temperature` profile removed so that
the host supplies it.

```c
/* Build a model whose temperature profile comes from the host. */
static tt_status create(const char *path, size_t layers, const double *temperature_edges,
                        tt_model **model, tt_error *error) {
    tt_config *config = NULL;
    tt_status status = tt_config_read_file(path, &config, error);
    if (status)
        return status;
    tt_profile temperature = {0};
    status = tt_profile_create(layers, &temperature);
    if (!status)
        status = tt_profile_update(&temperature, temperature_edges, NULL, NULL, NULL, NULL);
    if (!status) {
        const tt_named_profile profiles[] = {{"temperature", "K", &temperature}};
        const tt_model_inputs inputs = {.profile_count = 1, .profiles = profiles};
        status = tt_model_create_with_inputs(tt_config_root(config), NULL, &inputs, model, error);
    }
    tt_profile_destroy(&temperature); /* the model keeps its own copy */
    tt_config_destroy(config);
    return status;
}

/* One host column. */
typedef struct {
    const double *temperature; /* K, at the levels */
    const double *air;         /* molecule cm-3, at the levels */
    const double *air_columns; /* molecule cm-2, per layer */
    double air_above_top;      /* molecule cm-2 above the model top */
    double zenith;             /* degrees */
} host_column;

static tt_status run_column(tt_model *model, const host_column *c,
                            const tt_model_result **result, tt_error *error) {
    size_t layers = tt_model_shape(model).levels - 1;
    tt_status status = tt_model_update_profile(model, "temperature", "K", layers,
                                               c->temperature, NULL, NULL, NULL, NULL);
    if (!status)
        status = tt_model_update_profile(model, "air", "molecule cm-3", layers, c->air, NULL,
                                         c->air_columns, NULL, &c->air_above_top);
    if (!status)
        status = tt_model_run(model, c->zenith, 1.0, result, error);
    return status;
}
```

Update functions return only a status. `tt_status_string` describes it, and
`tt_error` is filled only by construction and runs.
`bench/turbotuv_bench.c` is a longer example: it updates temperature, air,
O2 and O3 for every column.

## Host inputs at construction

`tt_model_create_with_inputs` adds host-owned grids, profiles and radiators to
those the configuration defines:

```c
typedef struct {
    size_t grid_count;     const tt_named_grid *grids;
    size_t profile_count;  const tt_named_profile *profiles;
    size_t radiator_count; const tt_named_radiator *radiators;
} tt_model_inputs;
```

- A host input's name must be absent from the corresponding configuration
  list. Duplicates are errors.
- Grids are installed before profiles are built, and profiles before the
  radiators and rates that use them. A configuration can therefore refer to a
  host grid or profile by name.
- A host profile supplies all six `tt_profile` arrays. `tt_profile_create`
  followed by `tt_profile_update` fills them, as in the example.
- A host radiator (`tt_named_radiator`) supplies `layers × wavelengths`
  optical properties and is used as given. It can be replaced later with
  `tt_model_set_radiator`.
- All supplied data are copied and checked: shapes must match, and values
  must be finite.

## Execution mode

```c
tt_status tt_model_set_execution(tt_model *model, tt_execution execution);
```

`TT_EXECUTION_PREPARED`, the default, runs the column through the prepared
plan built with the model. `TT_EXECUTION_GENERIC` runs the direct translation
of TUV-x. The two give bit-identical results and the same status for every
input, because a prepared run that meets an input outside its assumptions
hands the column to the generic sequence. Selecting `PREPARED` returns
`TT_NOT_FOUND` if the plan could not be built, for example for lack of
memory; runs are then generic. See [Prepared Execution](Prepared-Execution).

On the `reaper` branch, `TT_EXECUTION_REAPER` (value 2) selects the additional
roundoff-gated executor and optional matching static kernels. Prepared/generic
values and the default are unchanged. See [REAPER](REAPER#selecting-the-mode)
for generation, ownership, fallback and the measured configuration.

## Threads and processes

A model has one active run at a time. Separate models are independent, with
no shared mutable state and no required MPI or OpenMP runtime. Create one
model per thread or MPI rank. A configuration document and the compiled data
can be shared by any number of threads while models are built.
`tests/test_parallel.c` runs four models on four threads at once and compares
4,410,208 values bit for bit with serial runs. It passes under
ThreadSanitizer.
