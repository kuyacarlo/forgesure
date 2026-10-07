# Local finalization notes

Status: locally improved, not remotely archived.

Source note says `FINALIZE & ARCHIVE`; local inspection shows a compact FastAPI steel-plate production optimizer with tests and Vercel routing. This copy was prepared as a bounded local closeout artifact only.

## What is here

- FastAPI app in `main.py` with `/ping`, `/`, and `/optimize` endpoints.
- Linear-programming optimization logic in `plate_service.py` using PuLP and pandas.
- Pydantic request/response models in `models.py`.
- Regression tests in `test_api.py`.
- Example request in `optimize_request.json`.

## Verification commands

```bash
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

## Remaining decision gates

- Remote archival was not performed by design.
- README still has no live demo/video link; add one only if a real demo exists.
- Repository currently tracks `__pycache__` bytecode files; remove them in a future authorized cleanup if publishing a final branch.
