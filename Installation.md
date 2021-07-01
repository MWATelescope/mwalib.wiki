# Install using cargo (for Rust users)

- Add `mwalib="0.*"` to your `Cargo.toml` file in your project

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

    For an example of using `mwalib` with C or python, look in the `examples`
    directory.

- (Optional) If modifying the ffi functions, a `cargo build` will automatically regenerate mwalib.h

# Or Installation via Github Release

As an alternative to building from source, we produce github releases whenever features or bug fixes are completed as tarballs. In the release you will find everything you need to use mwalib from C/C++/Python or any other language that can utilise shared libraries:

- lib/libmwalib.a      (Statically compiled library)
- lib/libmwalib.so     (Dynamic library for Linux)
- lib/libmwalib.dylib  (Dynamic library for MacOS)
- include/mwalib.h     (C Header file)
- CHANGELOG.md         (Change log for this and previous relases)
- LICENSE              (License for using mwalib in your projects)
- LICENSE-cfitsio      (Since libcfitsio is statically compiled into our static and dynamic libraries, we also include it's license)

NOTE: from release 0.3.2 onwards, libcfitsio is statically linked to mwalib in order to reduce issues with conflicting/incompatible versions of cfitsio. Therefore, there is no need for you to have cfitsio installed on your machine unless you are compiling from source.

To install on most Linux x86/64 distributions, the following would be all that is needed:

- Download release from mwalib [github releases](https://github.com/MWATelescope/mwalib/releases). (Where X.Y.Z is the current release version)

   ```bash
   wget "https://github.com/MWATelescope/mwalib/releases/download/vX.Y.Z/libmwalib-X.Y.Z-linux_x86_64.tar.gz" -O mwalib.tar.gz
   ```

- Untar the tarball

   ```bash
   mkdir mwalib
   tar xvf mwalib.tar.gz -C mwalib
   ```

- Install
  
  ```bash
  sudo cp mwalib/lib/libmwalib.* /usr/local/lib
  sudo cp mwalib/include/libmwalib.h /usr/local/include
  ```

- Register the library with ldconfig

 ```bash
 sudo ldconfig
 ```