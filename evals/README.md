# Evals

Held-out evaluation harness for BloodDeploy.

## Methodology

- **Golden cases**: `evals/cases.json` contains 14 held-out cases, each with an `id`, a raw JSON `input` string (fed to `process_json`) and the exact `expected` `Response` object. Cases cover all-pass, none-pass, mixed required/optional, optional-only readiness, duplicate/blank names, empty input, blocker ordering and readiness percentage math.
- **Invariants checked per case**: the full `Response` is compared field-by-field (`responses_equal`): `ok`, `error`, `ready`, `blockers`, `blocker_names`, `required_count`, `passed_count`, `optional_count`, `optional_failed_count`, `readiness_pct`, `total_checks`. Any decode failure is a failed case (sentinel error `"__decode_failed__"` never matches an expected case).
- **Score**: `pass_rate_bps = round(passed * 10000 / total)` in basis points (0 = 0). `failed_ids` lists the ids of failing cases.
- **Threshold**: the eval binary exits `0` only when `pass_rate_bps >= 9000` (90% pass rate); otherwise `1`. `evals/run.py` additionally asserts the threshold and that `passed + failed == total`.

## Files

- `eval.blood`: `namespace blood_deploy` — `EvalCase`, `EvalReport`, scorer helpers (`score_bps`, `threshold_ok`, `responses_equal`) and `pub fn eval_main() -> u8`. Also defines `namespace blood_deploy.eval_app` with `pub fn main()` because Blood requires a binary entry that uses capabilities to be named `main`.
- `eval_tests.blood`: unit tests for the scorer helpers (`blood test` picks them up).
- `cases.json`: held-out golden cases.
- `run.py`: builds the binary and runs it on `cases.json`.

## Commands

```bash
blood test                       # includes evals/eval_tests.blood
blood build blood_deploy.eval_app.main -o evals/eval_app
./evals/eval_app evals/cases.json
python3 evals/run.py             # builds, runs, asserts pass_rate_bps >= 9000
```
