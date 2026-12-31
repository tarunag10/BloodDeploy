# Contributing to BloodDeploy

Thanks for helping improve BloodDeploy.

## Setup

- Install Blood `0.0.28` (`anomalyco/blood` release `v0.0.28`) and a C compiler (`clang`).
- Run `blood pkg lock` in the repository root and in `desktop/` to fetch dependencies.

## Local checks

Run these before every commit (CI runs the same set):

```sh
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build blood_deploy.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
```

Desktop changes additionally require, from `desktop/`:

```sh
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build deploy_desktop.main -o desktop-app
blood bench
```

## Rules

- `blood lint` must report 0 findings; `blood check` must pass.
- Keep the JSON contract backward compatible: existing fields keep their meaning; new fields are additive.
- Keep integer math overflow-safe (use `bloodworks.fits`) and avoid floating point.
- Keep `process_json(text: str) -> str fails { std.json.Bad }` signature unchanged.
- If you change `workflow.blood`, regenerate `desktop/kernel.blood` as the namespace-renamed prefix up to `pub fn bench_workflow` (CI verifies exact parity).
- Add or update tests in `workflow_tests.blood`, `desktop/desktop_tests.blood` and `evals/eval_tests.blood`, plus fixtures in `tests/cases.json` / `evals/cases.json` when behavior changes.
- Update `README.md` and `CHANGELOG.md` for user-facing changes.

## Commit style

Short imperative subject lines, e.g. `Add readiness breakdown to response`.
