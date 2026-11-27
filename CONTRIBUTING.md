# Contributing

## Setup

```
python -m venv .venv
.venv/Scripts/python -m pip install -e ".[dev]"
.venv/Scripts/python -m pytest -q
```

On macOS or Linux, use `.venv/bin/python`. For the site: `cd web && npm ci && npm test`.

## Rules for changes

- Every change comes with a test, and the full suite passes before you open a pull request.
- Keep modules small and the Python plain. Don't add a dependency when a few lines will do.
- Back every number in the README with a report saved in `eval/reports/`.
- Don't write claims like "100% secure" or "blocks all attacks". Say what you measured, on which model, and how often.
- Keep secrets out of git. Real keys go in a local `.env`, which git ignores.
- Commit messages stay short and plain: `fix: ...`, `feat: ...`, `docs: ...`.

## Red-team code

Attack tools target the built-in sandbox only. Never point them at a system you don't own or don't have written permission to test.
