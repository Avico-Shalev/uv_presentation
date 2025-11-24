---
layout: two-cols-header-top
---

# uv vs pip

::left::

## pip limitations

* No lockfile
* No resolver caching
* No per-package source selection
* No Python management
* No workspace support
* Multi-index behavior is unsafe
* requirements.txt is not deterministic

::right::

## uv improvements

* Lockfile reproducibility
* Full resolver
* Faster
* Explicit sources
* Workspace and override support
* Python version management
* `uv run` avoids activation
