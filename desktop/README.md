# BloodDeploy native desktop app

A small native Blood UI over the BloodDeploy domain kernel. It determines deployment readiness and lists unmet required checks from supplied gate records; it does not deploy.

## Features

- Header and short description.
- Editable JSON input field (pre-filled with a built-in sample).
- **Analyze** — validates input and fills the summary panel; shows domain errors (`missing checks`, `invalid or duplicate check`, `item limit`, `input too large`) or `Invalid JSON`.
- **Load sample** — restores the built-in sample JSON.
- **Clear** — empties the input and resets the summary.
- Summary panel lines: ready, blockers, required checks, passed checks, optional failures, readiness percentage, total checks and a status line.

## Kernel parity

`kernel.blood` is a namespace-renamed snapshot of the repository's `workflow.blood` up to `pub fn bench_workflow`. CI checks exact parity, so domain changes in the root must be mirrored here.

## Commands

```sh
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build deploy_desktop.main -o desktop-app
blood bench
./desktop-app
```

## Limitations

Exploratory headless-tested UI prototype; no deployment, networking or persistence.
