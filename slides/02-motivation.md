# Motivation: Python Packaging Pain Points

Common frustrations:

<v-clicks>

* `pip` installs are not reproducible
* requirements.txt drift → different environments per machine
* pip + multiple indexes = unsafe "highest version wins" behavior
* conda environment solves are slow
* Every conda environment duplicates a full Python installation
* Mixing pip + conda often breaks environments
* Too many tools (pip, pipx, venv, poetry, pyenv, conda, pip-tools…)
* Environment activation confusion

</v-clicks>

**Goal:** a single, fast, predictable, secure ecosystem for Python development.
