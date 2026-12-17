# AI-Powered Diabetes Management System

A Type 1 Diabetes academic research platform connecting meal recognition, confirmed nutrition, CGM history, insulin records, metabolic memory and experimental glucose forecasting.

## Run the interactive demonstration

Install Python 3.12, uv 0.13.6, Node 24 and Docker with Linux containers. From the repository root in PowerShell:

```powershell
uv sync --frozen --all-packages
npm ci
$env:T1D_DEMO_RESEARCH = '1'
uv run --frozen --no-sync python scripts/academic_demo.py
```

On macOS/Linux use `T1D_DEMO_RESEARCH=1 uv run --frozen --no-sync python scripts/academic_demo.py` for the last two lines.

Open http://127.0.0.1:3000/research/milestone-d. The launcher prints temporary study, patient and role credentials. It provisions a disposable synthetic database and starts the API and web app. Keep the terminal running. Ctrl+C stops the session and discards disposable resources.

The baseline demo supports manual food confirmation without external weights. Image inference needs an authorized ONNX candidate and manifest digest. See the [complete demo runbook](docs/final-demo-runbook.md) for alternate ports, authorized artifacts and the faculty walkthrough.

## Repository layout

| Path | Contents |
| --- | --- |
| `apps/web/` | Next.js application, timeline and evidence views |
| `apps/api/` | FastAPI, canonical records, nutrition, authorization and research orchestration |
| `services/vision/` | Image validation and controlled inference |
| `packages/shared-contracts/` | Generated schemas and TypeScript contracts |
| `phases/phase-05-memory/` | Meal episodes and structured, vector and graph retrieval |
| `phases/phase-06-forecasting/` | Offline forecasting, features and uncertainty |
| `phases/phase-07-personalization/` | Controlled patient-specific forecasting research |
| `phases/phase-08-safety/` | Research eligibility and safety qualification |
| `phases/research_qualification/` | Protocols, results, figures and manuscript draft |
| `infrastructure/` | Migrations and local service configuration |
| `scripts/` | Demo launcher, generators and disposable test runners |
| `tests/` | Synthetic application, service and browser regressions |
| `docs/` | Architecture, setup, reviews and acceptance evidence |

## Start reading here

- [Phase guide and documentation index](docs/PROJECT-GUIDE.md)
- [Integrated installation](docs/final-installation-guide.md)
- [Current engineering scope and remaining gates](docs/final-engineering-closure.md)
- [Research results](phases/research_qualification/advanced/README.md)
- [V2 architecture](docs/architecture-v2.md)
- [Import history and checkpoints](docs/REPOSITORY-PROVENANCE.md)

## Verify an installation

```sh
uv run --frozen --no-sync python scripts/export_contracts.py --check
npm run lint
npm run typecheck
npm run test:web
npm run build
uv run --frozen --no-sync python scripts/run_memory_tests.py
```

The last command needs Docker and provisions disposable services. Previous qualification applies to the commits and environments named in each report. New GitHub Actions results apply to this repository's commits.

## Research scope and attribution

Forecasting and personalization remain investigational. Clinically validated insulin doses and treatment instructions are outside the qualified scope. Remaining acceptance, Windows browser and clinical validation requirements are documented in the engineering reports.

Developed collaboratively by Prasanna and Archit. Original authorship is retained in Git history. Source datasets, credentials, private patient observations and restricted weights must stay outside Git. Model and dataset rights remain governed by their originating terms.
