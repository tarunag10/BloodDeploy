# Changelog

## v1.0.0 (2026-12-31)

- Toolchain pinned to Blood `0.0.28` (root + desktop packages and CI workflows).
- Domain completion: added `blocker_names`, `required_count`, `passed_count`, `optional_count`, `optional_failed_count`, `readiness_pct` and `total_checks`; `blockers` is the count of unmet required checks.
- Validation preserved: 4096-item limit, non-empty items, unique non-blank names, 1 MiB input cap.
- `workflow_tests.blood`: 14 tests covering pass/fail mixes, optional handling, limits, duplicate/blank names, determinism, percentage math and blocker order.
- Desktop app expanded: header, description, editable input, Analyze / Load sample / Clear buttons, summary panel and status line; 7 UI tests.
- Evaluation harness in `evals/` with 14 held-out cases, scorer helpers, native eval binary, Python runner and 4 scorer tests.
- Benchmarks: added `bench_blocker_scan` alongside `bench_workflow`.
- Integration fixtures expanded to 10 cases; docs (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`), examples and `LICENSE`.

## v0.1.0

- Initial experimental BloodDeploy CLI: `Item`/`Request`/`Response`, `plan`, `process_json`, 3 workflow tests, desktop prototype and integration fixtures.
