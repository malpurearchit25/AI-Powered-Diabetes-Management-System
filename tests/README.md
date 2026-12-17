# Testing the project

Run commands from the repository root after [installing dependencies](../docs/final-installation-guide.md). Use `npm.cmd` in Windows PowerShell if script execution is restricted.

## Without Docker

```sh
uv run --frozen --no-sync python scripts/export_contracts.py --check
uv run --frozen --no-sync pytest -q --ignore=tests/integration
npm run lint
npm run typecheck
npm run test:web
npm run build
```

The default Python test paths include this directory and the Phase 05 and 06 suites. [Independent research checks](../.github/workflows/independent-research.yml) cover additional experiments, including Phases 07 and 08. The web tests live beside the [components](../apps/web/src/components/) and [client code](../apps/web/src/lib/).

## With Docker running Linux containers

Choose the runner for the services under test. Each provisions disposable resources.

| Coverage | Command |
| --- | --- |
| Database migrations, isolation and integration | `uv run --frozen --no-sync python scripts/run_database_tests.py` |
| Database tests with Neo4j and memory retrieval | `uv run --frozen --no-sync python scripts/run_memory_tests.py` |

A skipped integration test provides no evidence for the underlying service. Compare hosted results with the exact commit in [GitHub Actions](https://github.com/malpurearchit25/AI-Powered-Diabetes-Management-System/actions).

## Fixture rules

[Example contracts and glucose history](fixtures/) use synthetic data. Tests also use fictional identifiers, generated images and invalid inputs to exercise access checks, corrections and error handling. Keep real records, credentials, datasets and model weights out of fixtures. Software test results do not establish clinical validity.
