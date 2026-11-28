# Python

A practical starting point for modern Python projects.

## Quick reference
- Use isolated environments and keep dependencies reproducible.
- Use `pyproject.toml` for project and tool configuration.
- Add type hints, tests, formatting, and linting as the project grows.

## Notes

```sh
python -m venv .venv
# Activate the environment for your shell, then:
python -m pip install requests
python -m pip freeze
```

Do not commit virtual environments or `.env` files. Validate external data at runtime; type hints do not validate input by themselves.

## Documentation
- [https://docs.python.org/3/](https://docs.python.org/3/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
