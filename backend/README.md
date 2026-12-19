# DeviceOps backend

Chapter 02 foundation: a single-process FastAPI application for synthetic devices. No registry or durable storage is implemented yet.

## Local setup

Use Python 3.12 or newer (initial smoke test used 3.13.5). From the repository root:

```sh
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m pytest -q
python -m uvicorn app.main:app --workers 1
```

On Windows PowerShell activate with `.\.venv\Scripts\Activate.ps1` instead. Use `python3` for venv creation if required on your system.

In another terminal:

```sh
curl http://127.0.0.1:8000/health
```

Expected: HTTP 200 and `{"status":"ok"}`. Interactive API docs: http://127.0.0.1:8000/docs.

The health endpoint is liveness only. Direct dependencies are pinned; transitive dependencies are not locked. The initial health test passed using preinstalled dependencies in a separate Python 3.13.5 environment; clean virtual-environment installation and learner-local startup remain unverified.
