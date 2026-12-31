# BloodDeploy

Native Blood JSON CLI that determines deployment readiness and lists unmet required checks from a supplied gate record. It does not deploy anything.

**Status: complete, v1.0.0.** Built with Blood `0.0.28` (pinned toolchain) and the pinned `bloodworks` core `0.1.1`. Part of [BloodWorks](https://github.com/tarunag10/BloodWorks).

## Capabilities

- Evaluate a list of deployment gate checks (`name`, `required`, `passed`) in input order.
- Report readiness (`ready` is true when no required check is unmet).
- Report the number of blockers and the ordered names of unmet required checks.
- Report required/passed counts, optional counts/failures, total checks and guarded readiness percentage.
- Enforce a 4096-item limit, non-empty input, unique non-blank names and a 1 MiB input cap.
- Reject malformed JSON with exit code 2; domain rejection returns `ok: false` with an error string and exit code 0.
- Native desktop UI over the same domain kernel with Analyze, Load sample and Clear actions.
- Held-out evaluation harness, benchmarks and exact-JSON integration fixtures.

## JSON contract

Input (`Request`):

```json
{"items":[{"name":"tests","required":true,"passed":false},{"name":"docs","required":false,"passed":false}]}
```

Output (`Response`):

```json
{"ok":true,"error":"","ready":false,"blockers":1,"blocker_names":["tests"],"required_count":1,"passed_count":0,"optional_count":1,"optional_failed_count":1,"readiness_pct":0,"total_checks":2}
```

Field semantics:

- `ok` / `error`: domain validation result; on failure all numeric fields are 0 and `blocker_names` is empty.
- `ready`: `blockers == 0` when `ok` is true.
- `blockers`: count of required checks with `passed: false`; `blocker_names`: their names in input order.
- `required_count`: total required checks; `passed_count`: required checks that passed.
- `optional_count`: total optional checks; `optional_failed_count`: optional checks with `passed: false`.
- `readiness_pct`: `passed_count * 100 / required_count` (floor, guarded; 100 when there are no required checks).
- `total_checks`: number of input items.

Validation errors (exact strings): `item limit` (more than 4096 items), `missing checks` (empty items), `invalid or duplicate check` (blank or duplicate name), `input too large` (over 1 MiB of JSON text).

## Limits

- Input text capped at 1 MiB (1048576 bytes).
- At most 4096 checks per request.
- Names must be unique and non-blank after trimming.
- No deployment, network access or persistence is performed.

## Commands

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

The CLI reads JSON from stdin and writes JSON to stdout. Exit codes: `0` for successful evaluation or a domain `ok: false` result, `1` for I/O errors, `2` for malformed input/JSON.

## Desktop app

`desktop/` is a separate Blood package with a native UI over a parity-checked copy of the domain (`desktop/kernel.blood`). It offers an editable JSON field, **Analyze**, **Load sample** and **Clear** buttons, a summary panel (ready, blockers, required/passed counts, optional failures, readiness percentage, total checks) and a status line. See `desktop/README.md`.

## Architecture

- `workflow.blood`: pure domain types, `plan`, `process_json`, `bench_workflow`, `bench_blocker_scan`.
- `main.blood`: CLI wrapper (stdin -> JSON -> stdout).
- `desktop/`: native UI package mirroring the domain kernel.
- `evals/`: held-out cases, Blood scorer, Python runner.
- `tests/`: exact-equality integration fixtures.
- `docs/ARCHITECTURE.md`: detailed design and semantics.

## Limitations

- Readiness is limited to the supplied gate record; BloodDeploy does not discover checks or deploy.
- The desktop app is an exploratory headless-tested UI prototype, not a packaged production installer.
- Benchmarks measure small in-process workflows, not rendering or I/O throughput.
- Validation is structural; check names are opaque strings and no external gate provider is queried.

## Blood fleet

Part of the [BloodWorks](https://github.com/tarunag10/BloodWorks) Blood fleet — hub README, [catalog](https://github.com/tarunag10/BloodWorks/blob/main/catalog.json) and the generated [verification ledger](https://github.com/tarunag10/BloodWorks/blob/main/docs/FLEET_VERIFICATION.md).

<details>
<summary>All 30 Blood repositories</summary>

- [BloodWorks](https://github.com/tarunag10/BloodWorks) — hub: catalog, ledger, shared packages
- [Blood-AI-Switchboard](https://github.com/tarunag10/Blood-AI-Switchboard)
- [BloodAPI](https://github.com/tarunag10/BloodAPI)
- [BloodAgentOS](https://github.com/tarunag10/BloodAgentOS)
- [BloodBenchmark](https://github.com/tarunag10/BloodBenchmark)
- [BloodBrowser](https://github.com/tarunag10/BloodBrowser)
- [BloodBuild](https://github.com/tarunag10/BloodBuild)
- [BloodCache](https://github.com/tarunag10/BloodCache)
- [BloodCode](https://github.com/tarunag10/BloodCode)
- [BloodContextForge](https://github.com/tarunag10/BloodContextForge)
- [BloodContract](https://github.com/tarunag10/BloodContract)
- [BloodDB](https://github.com/tarunag10/BloodDB)
- [BloodDeploy](https://github.com/tarunag10/BloodDeploy)
- [BloodDocument](https://github.com/tarunag10/BloodDocument)
- [BloodDrive](https://github.com/tarunag10/BloodDrive)
- [BloodEvidence](https://github.com/tarunag10/BloodEvidence)
- [BloodFlow](https://github.com/tarunag10/BloodFlow)
- [BloodGit](https://github.com/tarunag10/BloodGit)
- [BloodInference](https://github.com/tarunag10/BloodInference)
- [BloodLegalLint](https://github.com/tarunag10/BloodLegalLint)
- [BloodObserve](https://github.com/tarunag10/BloodObserve)
- [BloodQueue](https://github.com/tarunag10/BloodQueue)
- [BloodReason](https://github.com/tarunag10/BloodReason)
- [BloodRegulatory](https://github.com/tarunag10/BloodRegulatory)
- [BloodResearch](https://github.com/tarunag10/BloodResearch)
- [BloodStudio](https://github.com/tarunag10/BloodStudio)
- [BloodTerminal](https://github.com/tarunag10/BloodTerminal)
- [BloodTest](https://github.com/tarunag10/BloodTest)
- [BloodTransaction](https://github.com/tarunag10/BloodTransaction)
- [BloodVector](https://github.com/tarunag10/BloodVector)

</details>
