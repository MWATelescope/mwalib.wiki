# Using pip

Simply install with pip.

```bash
pip install mwalib
```

# Build from source

You can build from source with [maturin](https://github.com/PyO3/maturin).

* Clone the mwalib repository

* With a new or existing Python virtual environment, install maturin:

```bash
pip install maturin[patchelf]
```

* Now build a local python package for mwalib:

```bash
maturin develop --features=python
```