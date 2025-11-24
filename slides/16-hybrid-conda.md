---
layout: two-cols-header-top
---

<style>
.two-cols-header-top {
  column-gap: 3rem !important;
}
</style>

# Solution: Use uv *Inside* a Conda Environment

Your migration bridge.

::left::

## Why?

* Keep the conda-forge native binaries
* Use uv for all Python packaging
* Gain lockfiles, reproducibility, and speed
* Avoid pip-CONDA conflicts

uv manages Python-level dependencies.
Conda handles native libraries.

::right::

## Example

```sh
conda create -n hybrid python=3.12 gdal proj geos
conda activate hybrid
pip install uv
uv venv --system-site-packages
uv add fastapi
uv sync
```

**Key:** `--system-site-packages` lets your `.venv` access conda's native binaries while keeping Python packages isolated.
