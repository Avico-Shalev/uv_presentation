# Useful uv Commands

Python:

```sh
uv python install 3.12
uv venv --python 3.12
```

Add / override:

```sh
uv add fastapi
uv add data-core --override ./data-core
```

Sync:

```sh
uv sync
uv sync --no-install-package
uv sync --all-extras
```

pip mode:

```sh
uv pip install numpy
```
