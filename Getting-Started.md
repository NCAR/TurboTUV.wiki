# Getting Started

## Requirements

- A C11 compiler and CMake 3.20 or newer. The library needs only the C
  standard library and the system math library; the configuration parser
  (LibYAML 0.2.5) is bundled with private symbol names.
- Optional: the NetCDF C library, for NetCDF output from the runner
  (`-DTURBOTUV_NETCDF_OUTPUT=ON`).
- Optional: Python 3 for the runner test (`tests/test_cli.py`).
- For direct comparisons with the Fortran, see [Development](Development):
  a TUV-x checkout, a Fortran compiler, and NetCDF-Fortran.

No scientific data files are needed at run time. The 190 TUV-x data files
are compiled into the library, and configurations select them by their
upstream paths (for example `data/cross_sections/O3_1.nc`).

## Build and test

```sh
git clone git@github.com:NCAR/TurboTUV.git
cd TurboTUV
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release
cmake --build build/release -j
ctest --test-dir build/release --output-on-failure
```

The default build compiles the library, the runner `turbotuv`, the column
benchmark `turbotuv_bench`, and the C-only tests. The library is compiled with
`-ffp-contract=off` and without fast math. This keeps TUV-x's arithmetic:
results depend on the order and rounding of every operation, and fused
multiply-adds would change them.

| CMake option | Default | Effect |
| --- | --- | --- |
| `TURBOTUV_BUILD_CLI` | ON | build the `turbotuv` runner |
| `TURBOTUV_NETCDF_OUTPUT` | OFF | let the runner write NetCDF-4 (needs NetCDF C via pkg-config) |
| `TURBOTUV_BUILD_BENCHMARK` | ON | build `turbotuv_bench` (not installed) |
| `TURBOTUV_SANITIZE` | OFF | build with address and undefined-behavior sanitizers |
| `TURBOTUV_REFERENCE_BUILD` | empty | path to a built TUV-x: adds the Fortran comparison tests |
| `BUILD_TESTING` | ON | build the test suite (CTest) |

## Run the examples

The repository ships TUV-x's two example configurations, each as JSON and
YAML, unchanged. `tuv_5_4` reproduces the TUV 5.4 calculator: 109 photolysis
rates and 28 dose rates on 156 wavelength bins. `ts1_tsmlt` provides the photolysis
of the MOZART-TS1 and MOZART-TSMLT chemical mechanisms: 73 photolysis rates, 4
of them with heating, on 102 bins.

```sh
# Every edge of the configured time grid, using its solar profiles:
build/release/turbotuv examples/tuv_5_4.json --output results.json
# One column at a 30-degree solar zenith angle, unit radiation scale:
build/release/turbotuv examples/ts1_tsmlt.yml --zenith 30 --scale 1 > column.json
```

See [Command-Line Runner](Command-Line-Runner) for the options and the output
format.

## Call the library

`examples/column.c` is a complete caller:

```c
#include <turbotuv_model.h>
#include <stdio.h>
int main(int argc, char **argv) {
    if (argc != 2) {
        fprintf(stderr, "Usage: column CONFIG\n");
        return 2;
    }
    tt_config *config = NULL;
    tt_model *model = NULL;
    const tt_model_result *result = NULL;
    tt_error error;
    tt_status status = tt_config_read_file(argv[1], &config, &error);
    if (!status)
        status = tt_model_create(tt_config_root(config), NULL, &model, &error);
    tt_config_destroy(config); /* The model owns everything needed to run. */
    if (!status)
        status = tt_model_run(model, 30.0, 1.0, &result, &error);
    if (status)
        fprintf(stderr, "%s\n", error.message);
    else {
        tt_model_dimensions shape = tt_model_shape(model);
        for (size_t i = 0; i < shape.photolysis; ++i)
            printf("%s: %.17g s-1 at the surface\n",
                   tt_model_rate_name(model, TT_RATE_PHOTOLYSIS, i),
                   result->photolysis[i * shape.levels]);
    }
    tt_model_destroy(model);
    return status ? 1 : 0;
}
```

Every function returns a `tt_status` and, where useful, fills a `tt_error`
with a message and the configuration line and column. Rates are stored
`[rate][level]` with levels ascending from the surface.

## Install and link

```sh
cmake --install build/release --prefix /path/to/install
```

```cmake
find_package(TurboTUV CONFIG REQUIRED)
add_executable(column column.c)
target_link_libraries(column PRIVATE TurboTUV::turbotuv)
```

The installed package contains the three public headers (`turbotuv.h`,
`turbotuv_config.h`, `turbotuv_model.h`), the library, the runner, the
examples, and the TurboTUV and LibYAML licenses.

## Next steps

- [Host Model API](Host-Model-API) for updating columns from a host model;
- [Configuration](Configuration) for the configuration format;
- [Performance](Performance) to measure a build.
