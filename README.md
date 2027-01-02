# OMEGA TITAN v32007 — Performance Tracker

A Python package workspace for FractalMesh performance-tracking tooling.

## Project layout

- `perf_tracker/` — installable Python package.
- `tracker/` — tracker-related application code.
- `tests/` — test sources.
- `scripts/` — helper scripts.
- `docs/` — project documentation.
- `pyproject.toml` — package metadata.

## Requirements and setup

The package metadata declares Python 3.10 or later and no mandatory runtime dependencies.

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e .
```

Review the test files and scripts before selecting a test or execution command; the package manifest does not declare a test runner.

## Integration boundaries

The repository description references MCP governance, x402 commerce, SLM and Hermes concepts. Their presence in project descriptions is not proof of live payment rails or connected services. Keep credentials out of Git and do not publish private contact details or payment links in source documentation.

## Status

Treat this as a source repository until its tests, runtime dependencies, service endpoints and deployment target have been independently verified.
