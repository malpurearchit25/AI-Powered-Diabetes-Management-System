# AI-Powered Diabetes Management System

Explore how meals, recorded insulin injections and activity relate to glucose trends in Type 1 diabetes. The web app lets researchers correct meal entries, inspect gaps in continuous glucose monitor (CGM) readings and review experimental forecasts against the observations behind them.

[Project guide](docs/PROJECT-GUIDE.md) · [Demo walkthrough](docs/final-demo-runbook.md) · [Research results](phases/research_qualification/advanced/README.md) · [Test results on GitHub](https://github.com/malpurearchit25/AI-Powered-Diabetes-Management-System/actions/workflows/ci.yml)

**Research use only.** Use fictional data in both demos. The app records insulin history. It does not recommend doses, deliver insulin or connect to a live glucose sensor.

## Try the interface

Use **Node.js 24**. Run these commands from the repository root in PowerShell. On macOS or Linux, replace `npm.cmd` with `npm`.

```powershell
node --version
npm.cmd ci
npm.cmd run dev:web
```

Open [the browser preview](http://127.0.0.1:3000/research). Choose **Meals**, select **Synthetic steamed bowl**, enter **100** grams and click **Add component**. Confirm the mock meal and check **Timeline**. Refreshing clears the entries. The preview works without Python, Docker or credentials.

## Run the connected demo

Stop the preview with **Ctrl+C** first. Use **Python 3.12**, **uv 0.13.6**, **Node.js 24** and **Docker running Linux containers**. On a fresh checkout, install the web dependencies first with `npm.cmd ci` in PowerShell or `npm ci` on macOS or Linux.

```powershell
docker info --format '{{.OSType}}'
uv sync --frozen --all-packages
$env:T1D_DEMO_RESEARCH = '1'
uv run --frozen --no-sync python scripts/academic_demo.py
```

On macOS or Linux, replace the last two lines with `T1D_DEMO_RESEARCH=1 uv run --frozen --no-sync python scripts/academic_demo.py`.

1. Check that Docker reports `linux`. Wait for the launcher to print the workspace URL and temporary credentials.
2. Open [the connected workspace](http://127.0.0.1:3000/research/milestone-d). Copy **Study UUID** and **Patient UUID**, then paste the **Submitter credential** into **Session credential**. Select **Open authorized workspace**.
3. Try **Forecast research** while the initial readings are fresh. Review the input revisions and intervals. The demo can withhold a forecast when readings go stale.
4. Press **Ctrl+C** in the terminal to stop the services and discard the synthetic study.

Manual meal confirmation works out of the box. Image recognition requires an authorized ONNX model and a matching manifest digest. See [demo options and alternate ports](docs/final-demo-runbook.md).

### If the page does not open

| Symptom | What to check |
| --- | --- |
| The browser shows a JSON error on port 8001 | That port serves the API. Open the web interface on port 3000. |
| The connected page returns 404 | The preview leaves this page disabled. Stop the preview and start the connected demo. |
| The launcher rejects Node | Check `node --version` in the launch terminal. The launcher requires version 24. |
| Docker is unavailable | Use the browser preview. The connected demo provisions disposable database services. |

## Explore the repository

| Area | Start here |
| --- | --- |
| Interface and API | [Next.js screens](apps/web/src/app/) · [FastAPI application](apps/api/src/t1d_api/) · [Shared contracts](packages/shared-contracts/) |
| Meal analysis | [Food recognition](services/vision/) · [Nutrition](apps/api/src/t1d_api/nutrition/) · [Confirmed records](apps/api/src/t1d_api/milestone_d/) |
| Metabolic research | [Memory](phases/phase-05-memory/) · [Forecasting](phases/phase-06-forecasting/) · [Personalization](phases/phase-07-personalization/) · [Safety](phases/phase-08-safety/) |
| Experiments | [Protocols and results](phases/research_qualification/) · [Model card](phases/research_qualification/forecast/MODEL_CARD.md) · [Manuscript](phases/research_qualification/advanced/paper/MANUSCRIPT.md) |
| Development | [Test commands](tests/) · [Migrations](infrastructure/migrations/) · [Scripts](scripts/) · [Contributing](CONTRIBUTING.md) |
| Project records | [Documentation](docs/) · [Architecture](docs/architecture-v2.md) · [Remaining checks](docs/final-engineering-closure.md) · [Repository history](docs/REPOSITORY-PROVENANCE.md) |

Developed by Archit and Prasanna. Keep private records, credentials, restricted datasets and model weights outside Git. [Artifact requirements](docs/final-artifact-inventory.md) describe what the repository includes.
