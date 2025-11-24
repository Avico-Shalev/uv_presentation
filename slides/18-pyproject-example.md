# pyproject.toml Example (Sources + Workspace)

```toml {1-12|15-18|20-21|24-29|32-34|all}{maxHeight:'350px'}
[project]
name = "geo-app"
version = "0.1.0"
dependencies = [
    "fastapi",
    "pydantic",
    "uvicorn",
    "geo-utils",      # workspace member
    "core-engine",    # workspace member
    "rasterio",       # from custom index
    "numpy",          # override version
]

# Custom index with authentication
[[tool.uv.index]]
name = "private-geo"
url = "https://geo-packages.company.com/simple"
explicit = true  # Only use when explicitly referenced

[tool.uv.workspace]
members = ["libs/geo-utils", "libs/core-engine"]

# Package sources configuration
[tool.uv.sources]
geo-utils = { workspace = true }
core-engine = { workspace = true }
rasterio = { index = "private-geo" }
custom-lib = { url = "https://github.com/org/repo/archive/main.zip" }
ml-utils = { git = "https://github.com/org/ml-utils", tag = "v1.2.3" }

# Override dependencies (pin or change versions)
[tool.uv.override-dependencies]
numpy = ">=1.26.0,<2.0"  # Override to specific version range
requests = "==2.31.0"     # Pin exact version
```
