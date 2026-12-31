# BloodDeploy architecture

## Layers

1. **Domain (`workflow.blood`)** — pure, capability-free functions and records.
   - `Item { name: str, required: bool, passed: bool }`, `Request { items: Vec<Item> }`, `Response` with `@derive(std.Json)` so decode/encode are generated.
   - `plan(req: Request) -> Response`: validates in one pass, accumulating required/passed/optional counters and ordered blocker names. `readiness_pct` uses `passed_count * 100 / required_count` with a 100 guard when there are no required checks.
   - `process_json(text) -> str fails { std.json.Bad }`: rejects text over 1 MiB with an encoded `bad("input too large")`, then decodes, plans and encodes.
   - Constants `MAX_ITEMS = 4096`, `MAX_INPUT_BYTES = 1048576`.
   - Error responses are constructed by `bad(message)`: `ok: false`, all numeric fields 0, empty `blocker_names`, preserving exact error strings (`item limit`, `missing checks`, `invalid or duplicate check`).
2. **CLI (`main.blood`)** — reads stdin up to `MAX_INPUT_BYTES` bytes, calls `process_json`, writes JSON to stdout. Exit codes: 0 success (including `ok:false` validation results), 1 `std.sys.IoError`, 2 `std.Malformed` / `std.json.Bad`.
3. **Desktop (`desktop/`)** — separate Blood package depending on `ui` (with FFI allowance) and `bloodworks`.
   - `kernel.blood` is an exact namespace-renamed snapshot of the domain prefix (everything before `pub fn bench_workflow`), verified by the desktop CI workflow.
   - `main.blood`: `Msg { Edit(str), Analyze, LoadSample, Clear }`, `State` with input + status + summary lines, `analyze_summary(input)` returning a `Summary`, and `draw`/`on` for the `ui.Scene`/`ui.View` API. Status line shows `Ready`, `Analysis complete: N checks`, `Invalid JSON`, `Input exceeds 1 MiB`, `Sample loaded`, or the domain error string.
4. **Evaluation (`evals/`)** — `eval.blood` declares `namespace blood_deploy` with `EvalCase`, `EvalReport`, `score_bps`, `threshold_ok`, `responses_equal`, `eval_main`, plus `namespace blood_deploy.eval_app { pub fn main() }` as the binary entry wrapper (Blood requires entries with `needs` to be named `main`). `run.py` builds and asserts `pass_rate_bps >= 9000`.
5. **Fixtures (`tests/`)** — `cases.json` golden inputs/expected outputs exercised through the compiled `app` binary by `integration.py` (exact JSON equality), plus malformed inputs must exit 2.

## Semantics

- `required_count` counts items with `required: true`; `passed_count` counts those required items with `passed: true`; `optional_count` counts `required: false`; `optional_failed_count` counts optional items with `passed: false`.
- `blockers` = number of required items with `passed: false`; `blocker_names` lists those names in input order.
- `ready` = `blockers == 0`; optional failures never affect readiness.
- `readiness_pct` = floor of `passed_count * 100 / required_count`; 100 when `required_count == 0`.
- Input must be non-empty and at most 4096 items; names must be non-blank after trimming and unique.
- On any domain error, all counters are 0, `ready` is false and `blocker_names` is empty.

## Benchmarks

`bench_workflow` exercises JSON decode/encode on a two-item payload; `bench_blocker_scan` builds 4096 checks and runs `plan` each step, mixing `blockers` and `readiness_pct` with `black_box`.

## Dependencies

`bloodworks` core (Git, pinned rev `1530f09bf38057655e7bdf5b6d4a698cc35c6191`, path `packages/core`) supplies `bloodworks.fits`. The desktop package additionally uses the sibling `ui` package with `allow_ffi: true` and the `blood_ui_live_relayout_cb` callback allowance.
