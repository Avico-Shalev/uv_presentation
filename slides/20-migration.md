# Migration Path: pip → uv

1. Keep your repo the same
2. Add uv:

   ```sh
   uv init
   ```
3. Install your old requirements:

   ```sh
   uv pip install -r requirements.txt
   ```
4. Optionally convert to pyproject:

   ```sh
   uv add fastapi
   ```
5. Lock:

   ```sh
   uv sync
   ```

Smoothest migration path.
