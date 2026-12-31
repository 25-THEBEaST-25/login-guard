# Contributing

This is a small learning/demonstration project. Issues and pull requests are welcome.

## Development setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
```

## Running the tests

```bash
python -m pytest -q
```

CI runs the same suite on Python 3.8, 3.11 and 3.12.

## Guidelines

- Keep the tool a **simulator** — it should not grow real authentication or network behaviour.
- Add a test for any behaviour you change (lockout logic, validation, log format).
- Short, imperative commit subjects.
