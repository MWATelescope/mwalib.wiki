# Install using cargo

- Add `mwalib` to your `Cargo.toml` file in your project.
- You may want to include the feature "cfitsio-static" if you do not have the [CFITSIO](https://heasarc.gsfc.nasa.gov/fitsio/) library installed.

# Or Build From Source

You can build mwalib from source:

- Install rust

    `https://www.rust-lang.org/tools/install`

- Install cfitsio
    If using a package manager install the `cfitsio-dev` package.
    If building from source ensure you build it with with `--enable-reentrant` option.
       See: [FITSIO Homepage](https://heasarc.gsfc.nasa.gov/fitsio/)
    Alternatively get the fitsio-sys crate to compile cfitsio for you by adding `--features cfitsio-static` to your cargo build command (below).

- Compile the source

    `cargo build --release`

- Statically-linking cfitsio
    If any of the MWALIB_LINK_STATIC_CFITSIO, STATIC_CFITSIO or PKG_CONFIG_ALL_STATIC environment variables exist and are set to a non-zero value, rustc will statically link libcfitsio. The default is to dynamically link libcfitsio. This is an attempt to give developers the choice of having a static or dynamic link of the fits library to ease the build and deploy process.

- Use the dynamic-shared and/or static objects in the `target/release` directory

    e.g. on linux, `libmwalib.a` or `libmwalib.so`

    These have silly names because of how C historically links libraries. It's
    overall clearer to link "mwalib" than "mwa", so it is left like this.

    For an example of using `mwalib` with C, look in the `examples` directory.

- (Optional) If modifying the ffi functions, a `cargo build` will automatically regenerate mwalib.h