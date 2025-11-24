# uv in GitHub Actions

```yaml
steps:
  - uses: actions/checkout@v4
  - name: Install uv
    uses: astral-sh/setup-uv@v5
    with:
      python-version: '3.12'
  - name: Sync environment
    run: uv sync --dev
  - name: Run tests
    run: uv run pytest
```

Fast, repeatable CI.
