---
layout: two-cols-header-top
---
# Sources & Indexes

::left::

uv provides:

* Multiple indexes (PyPI, private repos, mirrors)
* Per-package source pinning
* Strict index boundaries
* No cross-index version leakage
* All sources recorded in `uv.lock`

Huge security improvement vs pip's multi-index behavior.

::right::

## Example: pyproject.toml

```toml {*}{maxHeight:'350px'}
# Additional indexes to search
[[tool.uv.index]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cpu"
explicit = true  # Only used when explicitly specified

[[tool.uv.index]]
name = "private-repo"
url = "https://private.example.com/simple"
explicit = false  # Searched for all packages

# Pin specific packages to specific sources
[[tool.uv.sources]]
name = "torch"
index = "pytorch"

[[tool.uv.sources]]
name = "internal-package"
index = "private-repo"

# Use Git repository as source
[[tool.uv.sources]]
name = "my-dev-package"
git = "https://github.com/user/repo.git"
rev = "main"

# Use local path as source
[[tool.uv.sources]]
name = "local-package"
path = "../local-package"
editable = true
```
