# vscode-nvda: Visual Studio Code project for the NVDA source repository

This repository contains a `.vscode` directory preconfigured for the [NVDA project repository](https://github.com/nvaccess/nvda).
It is included as a submodule in NVDA.

The following settings are configured in this project:

* Accessibility support is enabled
* ty is the Python language server and type checker
* When saving a file, a final new line is added to it, and extra new lines are trimmed from the end of the file when applicable. This ensures a uniform style across the project
* The default indentation is set to use tabs instead of spaces
* Testing within Code is enabled using the unittest framework

## Linting and type checking

Ruff lints and formats Python code.
ty checks types.
It also provides completions, hover and go to definition.
Both tools read their configuration from `pyproject.toml` in the NVDA repository.
The ty extension turns off the Python extension's own language server by default.

## Python interpreter

The NVDA build environment uses uv to create a virtual environment in `.venv`, at the root of the NVDA repository.
When that environment is selected, the ty extension uses the ty in it, which is the version pinned in NVDA's `uv.lock`.
