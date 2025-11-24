# Credentials Simplicity

* One credentials file
* No `.netrc`, `.pip.conf`, `.pypirc`, Poetry tokens
* Easy GitHub/CI integration via environment variables
* Supports multiple indexes with dedicated credentials

## Environment Variable Format

```bash
UV_INDEX_<name>_USERNAME=user
UV_INDEX_<name>_PASSWORD=token
```

Centralized, safe, minimal.
