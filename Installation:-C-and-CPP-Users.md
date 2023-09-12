We produce github releases whenever features or bug fixes are completed as tarballs. In the release you will find everything you need to use mwalib from C/C++/Python or any other language that can utilise shared libraries.

mwalib provides the following binaries and implementations with releases starting from v1.0.0 onwards:

| Filename  | Purpose  |
|-----------|----------|
|mwalib-vX.X.X-linux-x86-64.tar.gz | Linux "C"/"C++" compatible library - includes ".h" and "libmwalib.a" and "libmwalib.so" library files. |
|mwalib-vX.X.X-linux-python-x86-64.tar.gz | Linux compatible Python wheels. |
|mwalib-vX.X.X-macosx-x86-64.tar.gz | MacOSX "C"/"C++" compatible library - includes ".h" and "libmwalib.a" and "libmwalib.so" library files. |
|mwalib-vX.X.X-macosx-python-x86-64.tar.gz | MacOSX compatible Python wheels. |

NOTE: for Linux, more optimised builds are named with a v2 and v3 after the "x86-64". These suffixes denote that the compilation was optimised for the specified [CPU microarchitecture levels](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels), with "x86-64" being the most compatible with the very oldest CPUs. If you have a CPU which was manufactured after 2008 you are safe with x86-64-v2, and if it is newer than 2015 then you are safe using x86-64-v3.

Within the Linux and Mac non-python tarballs you will find the following files:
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
   wget "https://github.com/MWATelescope/mwalib/releases/download/vX.Y.Z/mwalib-vX.Y.Z-linux_x86_64.tar.gz" -O mwalib.tar.gz
   ```

- Untar the tarball

   ```bash
   mkdir mwalib
   tar xvf mwalib.tar.gz -C mwalib
   ```

- Install
  
  ```bash  
  sudo cp mwalib/libmwalib.* /usr/local/lib
  sudo cp mwalib/mwalib.h /usr/local/include
  ```

- Register the library with ldconfig

 ```bash
 sudo ldconfig
 ```

- You can then use mwalib by adding the include directive:

```C
#include "mwalib.h"
```

- And then compile with something like:

```bash
gcc sample_program.c -o sample_program -I path/to/include -lm -lpthread -ldl -L/path/to/mwalib.so -lmwalib
```