# Overrides (Deep Dependency Replacement)

Overrides let you:

* Replace a dependency of a dependency
* Use a dev version of an internal private package
* Patch a version across the entire environment
* Avoid editing many repos to point at the same dev version

Examples:

```sh
uv add analytics --override ./analytics
uv add data-core --override git+https://github.com/org/data-core
```

Overrides are **locked and reproducible**.
