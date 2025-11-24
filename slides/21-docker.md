# uv in Docker

```dockerfile {1-6|8-10|11-13|15-17|18-21|22-23|all}{maxHeight:'450px'}
# Stage 1: Builder - Start with Python 3.12 slim base
FROM python:3.12-slim AS builder
# Copy uv binary from official container (faster, no pip install needed)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
# Tell uv to use system Python (avoids downloading Python again, keeps venv clean)
ENV UV_PYTHON=python3.12

# Install Dependencies - Copy only lock files first (better Docker layer caching)
# Separate layer for dependencies (changes less often than code)
COPY uv.lock pyproject.toml ./
# --frozen: fail if lock is out of sync (ensures reproducibility)
# --no-dev: skip development dependencies (smaller image)
RUN uv sync --frozen --no-dev

# Stage 2: Production - Fresh slim image (smaller final image, no uv or build tools)
# Start fresh to avoid including uv and build artifacts
FROM python:3.12-slim
# Copy only the installed venv from builder (contains all runtime dependencies)
COPY --from=builder /.venv /.venv
# Add application code (only after dependencies are installed for better caching)
COPY . .
# Run app using venv's Python explicitly (ensures we use venv, not system Python)
CMD ["/.venv/bin/python", "main.py"]
```
