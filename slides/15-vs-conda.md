---
layout: two-cols-header-top
---

# uv vs conda (Miniforge Focus)

::left::

## Conda Strengths

* **conda-forge**: the best source of prebuilt native binaries
  * GDAL, GEOS, PROJ, rasterio, hdf5, ML packages
* Great cross-platform packaging
* Handles heavy scientific stacks well

## Conda Weaknesses

* Very slow solves
* Environment upgrades unpredictable
* Environments are huge (full Python per env)
* Mixing pip breaks conda's determinism
* No lockfile
* More complex activation/metadata model

::right::

## uv Advantages

* Fast
* Lightweight environments
* Reproducible lockfile
* Secure multi-index system
* Better for pure Python projects
* Easier for CI/CD, Docker, monorepos
