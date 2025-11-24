---
layout: two-cols-header-top
---

# What uv Replaces (and What It Doesn't)

::left::

## What uv Replaces

uv covers:

* `pip` (installer)
* `virtualenv` / `venv`
* `pipx` (isolated CLI tools)
* `pip-tools` / `pip-sync`
* `pyenv` (Python installation)
* Large parts of Poetry, PDM, Hatch (dependency & env management)
* Most conda use cases (except prebuilt native binaries)

::right::

## What uv Does *Not* Replace

uv is **not** a build system. It does **not** replace:

* setuptools
* hatchling
* poetry-core
* flit
* maturin / Cython / pybind11
* Wheel/sdist build logic

<br>

uv installs your project. Your build backend still builds it.
