# Hybrid Simplex Solver

A linear programming solver with an educational Dash interface and a FastAPI backend.

- **Learning mode** returns tableau snapshots, pivot decisions, and explanations.
- **Production mode** uses revised simplex and returns a compact result.

## Run locally

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-dev.txt
bash scripts/dev_up.sh
```

The development script starts the backend and frontend and prints their addresses. Run `bash scripts/test_smoke.sh` to execute the smoke suite.

## Architecture

| Directory | Responsibility |
| --- | --- |
| [backend/api](backend/api) | FastAPI request validation and solver routing. |
| [backend/algorithms](backend/algorithms) | Parsing, standardization, tableau simplex, Bland pivot rules, and revised simplex. |
| [frontend](frontend) | Dash layout, callbacks, and API client. |
| [tests/smoke](tests/smoke) | End-to-end checks for the supported solver modes. |
| [scripts](scripts) | Local development, benchmarks, and test entry points. |
| [legacy](legacy) | Earlier implementations kept for reference. |

The solve endpoint is `POST /api/v1/simplex/solve`. [Original API reference and algorithm notes in Vietnamese](docs/vi/README.md)
