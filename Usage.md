# Usage via C

In the `examples` directory, see `build_c_examples.sh`, `mwalib-print-context.c`, and`mwalib-sum-all-hdus.c` for examples of usage.

# Usage via Python

The primary Python interface to `mwalib` is [`pymwalib`](https://github.com/MWATelescope/pymwalib).

There are also a couple of simple examples Python scripts here that use mwalib's ffi interface instead; see`examples/mwalib-print-obs-context.py`, and `examples/mwalib-sum-all-hdus.py`.

# Usage in Rust

In the `examples` directory, see `mwalib-print-obs-context.rs` and `mwalib-print-obs-context.rs` for examples. Also run `cargo doc --open` to see
the rendered documentation (or view it [here](https://docs.rs/mwalib)).

# Usage approach

- Populate a Context struct (`MetafitsContext`, `CorrelatorContext` or `VoltageContext`)

    `CorrelatorContext` - Use this when you have a metafits file and one or more gpubox files. This struct provides information about the correlator observation and provides access to a `MetafitsContext` for metadata, as well as methods for reading raw visibility data.

    `MetafitsContext` - an efficient way to get access to most of the observation metadata. Only requires that you pass a valid MWA metafits file.

    `VoltageContext` - Use this when you have a metafits file and one or more recombined (or MWAX) voltage files. This struct provides information about the VCS observation and provides access to a `MetafitsContext` for metadata, and in an upcoming release- methods for reading raw voltage data.

    During creation of a `CorrelatorContext` or `MetafitsContext`, a number of checks are
    performed on the metadata and gpubox/voltage files to ensure consistency.
    Once created, the context is primed for reading data.

- Read raw data

    The `read_by_baseline` function associated with `CorrelatorContext` takes in a
    timestep index (see: `CorrelatorContext.timesteps` vector) and a coarse channel index
    (see: `CorrelatorContext.coarse_channels` vector) and will return a vector of 32bit
    floats. The data is organised as [baseline][fine_channel][polarisation][r][i].

    The `read_by_frequency` function is similar to `read_by_baseline` but outputs
    data in [fine_channel][baseline][polarisation][r][i] order.