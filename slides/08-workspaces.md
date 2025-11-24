---
layout: two-cols-header-top
---

# Workspaces (Local Sources)

::left::

Workspaces:

* Act as **first-class local sources**
* Replace `pip install -e`
* Override external packages automatically
* Guarantee consistent local development
* Share one lockfile and environment

Perfect for monorepos.

::right::

Example:

```toml
[tool.uv.workspace]
members = ["libs/geo-utils", "libs/core-engine"]

[tool.uv.sources]
geo-utils = { workspace = true }
core-engine = { workspace = true }
```
