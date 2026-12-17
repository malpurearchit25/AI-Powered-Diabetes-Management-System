# Run the web app and API separately

For the **connected demo** with a synthetic study, use the [demo launcher](final-demo-runbook.md). For the **browser preview** without any services, follow the [quick start](../README.md#try-the-interface).

The commands below are for debugging the API and web app in separate terminals. This setup exposes the readiness check and the preview. It does not provision a study, issue credentials or enable the connected workspace.

## Prerequisites and first-time setup
Use Python 3.12, Node.js 24, npm, Git and uv 0.13.6. See `.python-version` and `.nvmrc`. The standalone servers work without Docker. The connected demo and database tests require Docker with Linux containers. The shell examples use macOS/Linux syntax. In PowerShell use `npm.cmd` for npm and `Copy-Item` for `cp`.

If uv is already on PATH, use it directly. Otherwise bootstrap an isolated repository-local copy from the standard package registry, without changing system Python:

```sh
python3.12 -m venv .tools/uv
.tools/uv/bin/python -m pip install uv==0.13.6
export PATH="$PWD/.tools/uv/bin:$PATH"
```

From the repository root:

```sh
uv sync --frozen --all-packages --cache-dir .uv-cache
npm ci
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
```

Templates contain no actual credentials. `.env` files are ignored. uv is invoked with an explicit env file when desired; Pydantic Settings does not implicitly load arbitrary working-directory `.env` files. Next.js reads `apps/web/.env.local`. `NEXT_PUBLIC_` values are visible in browser bundles, and must never contain credentials. Frontend API-origin changes require restarting dev and rebuilding the production bundle.

## Start and stop
Use separate terminals from the repository root:

```sh
uv run --cache-dir .uv-cache --frozen --all-packages --no-sync --env-file apps/api/.env python -m t1d_api
npm run dev:web
```

Or `make api` and `make web` with default environment values. `make api` does not load `apps/api/.env`; use the explicit command above for that file. If using the local uv bootstrap without exporting PATH, `make api UV=.tools/uv/bin/uv` works. Stop each foreground server with Ctrl-C. Local defaults bind to loopback only; no service is publicly exposed. No startup command creates tables or enables external clinical processing.

Visit [the home page](http://127.0.0.1:3000) to check connectivity or [the browser preview](http://127.0.0.1:3000/research) to try fictional entries. Port 8001 serves the API. The API root can return `NOT_FOUND` even when the service is healthy. Check `/api/v1/health/ready` instead. Development API documentation is available at `/docs` and `/openapi.json`.

To test a production build locally, stop the web development server first.

```sh
NEXT_TELEMETRY_DISABLED=1 npm run build
NEXT_TELEMETRY_DISABLED=1 npm run start --workspace @t1d/web
```

## Configuration
- `T1D_ENVIRONMENT`: `development` by default; `test` disables docs/OpenAPI; `production` is deliberately rejected until an approved production design exists.
- `T1D_API_HOST`: loopback literal, default `127.0.0.1`; public host values fail validation.
- `T1D_API_PORT`: default 8001, integer 1024–65535.
- `T1D_CORS_ORIGINS`: JSON array of exact loopback HTTP(S) origins; defaults `http://localhost:3000` and `http://127.0.0.1:3000`. Wildcards, credentials, paths, query strings and external origins are rejected. The allowlist covers GET and POST with the configured headers.
- `T1D_READINESS_TIMEOUT_SECONDS`: positive float at most 10, default 1.0; operational probe bound, not a clinical freshness threshold.
- `NEXT_PUBLIC_API_BASE_URL`: browser-visible loopback API origin, default `http://127.0.0.1:8001`; no credentials/path/query accepted.
- `NEXT_TELEMETRY_DISABLED=1`: disables Next.js usage telemetry; Makefile and CI set it. No Sentry/OpenTelemetry exporter is configured.
- Optional database passwords/ports are documented separately in [local infrastructure](../infrastructure/docker/README.md). They are not API settings or readiness dependencies in Phase 01.

## Health and authentication
Routes use the approved `/api/v1` prefix:

```sh
curl --fail http://127.0.0.1:8001/api/v1/health/live
curl --fail http://127.0.0.1:8001/api/v1/health/ready
curl -i http://127.0.0.1:8001/api/v1/auth/session
```

Liveness is `200 {"status":"alive"}` independent of optional stores. Readiness is `200 {"status":"ready"}` after lifespan startup and enabled probes succeed; failed/throwing/timed-out probes yield `503` with the standard redacted error envelope. Phase 01 has no external-store-backed capabilities, so no store is implicitly declared available. Later wiring an external dependency requires registering and testing a real probe before enabling that capability.

The default authenticator denies access. A `401` from the session route is expected with no valid identity. Use the demo launcher for a temporary, scoped session with a synthetic study. A healthy API alone does not grant access to records.

Responses carry UUIDv4 `X-Request-ID` and `Cache-Control: no-store`. Valid incoming UUIDv4 IDs propagate; malformed IDs are replaced. Errors correlate through `error.correlation_id` and do not echo inputs or exception strings. Application operational logs allowlist timing/status/correlation metadata; Uvicorn access logging is disabled so paths/query strings do not enter access logs.

## Checks and shared contracts
```sh
make check-api
make check-web
# Or run all checks:
make check
```

Use `UV=.tools/uv/bin/uv` when needed. Exact component commands are visible in Makefile. Backend checks are Ruff lint and format, strict mypy, generated-contract drift, and pytest. Web checks are ESLint with zero warnings allowed, strict TypeScript, Vitest/Testing Library UI/client tests, and a production-shaped Next.js build. Tests use synthetic infrastructure inputs and no patient/health dataset fixtures.

```sh
uv run --cache-dir .uv-cache --frozen --all-packages --no-sync python scripts/export_contracts.py
uv run --cache-dir .uv-cache --frozen --all-packages --no-sync python scripts/export_contracts.py --check
```

The Python response models are authoritative. Generated JSON Schema and TypeScript live in `packages/shared-contracts`; do not hand-edit the generated files. The focused generator fails on unsupported schema constructs. Full OpenAPI generation is deferred until expanding API scope justifies it. See [shared contract README](../packages/shared-contracts/README.md).

[GitHub Actions](https://github.com/malpurearchit25/AI-Powered-Diabetes-Management-System/actions/workflows/ci.yml) reports backend, database and frontend jobs for each commit. See the [test guide](../tests/README.md) for additional research and service checks. Windows browser qualification is tracked separately.

## Optional Docker stores
See [infrastructure setup](../infrastructure/docker/README.md) for standalone local services. The demo and integration tests use their own disposable containers. Keep development credentials private and use synthetic records only.

## Troubleshooting and limitations
- **Address already in use:** do not kill an unknown process. Change backend `T1D_API_PORT` and frontend API origin together. For a different web port, run `npm exec --workspace @t1d/web -- next dev --webpack --hostname 127.0.0.1 --port 3001` and explicitly update both allowed origins. Ports do not auto-increment silently.
- **Backend indicator unavailable:** request readiness directly, check that the API is running, confirm configured origin/port, and inspect redacted logs. A 503 is not a usable result. Reload/rebuild after public env changes.
- **Import failure:** run workspace-wide `uv sync --frozen --all-packages`, not a root-only sync that omits `t1d-api`; keep commands at repository root.
- **Dependency drift:** use `npm ci` and frozen uv sync. Record every intentional version change in manifests, lockfiles and [dependency register](technology-stack.md). Do not blindly run `npm audit fix --force`.
- **Dependency advisories** · Record the lockfile revision and audit date with each finding. Earlier counts are specific to their dependency versions.
- **Browser unavailable:** UI state/client behavior are covered by DOM tests and served HTML checks; visual/mobile/browser integration and accessibility beyond semantic checks still require real-browser review.
- **No Docker:** backend and frontend run independently. Do not report container health or extension support as verified.
- **Connected workspace returns 404** · Start the [academic demo](final-demo-runbook.md) to enable this route. The standalone servers do not enable study workflows.

## Phase 02 database-enabled development

The standalone setup retains the Phase 01 access defaults. Optional synthetic data operations, separate ignored credentials, migration commands, runtime-role checks and isolated tests are in [database operations](database-operations.md). Export synthetic fixtures with `uv run --frozen --no-sync python scripts/generate_synthetic_data.py --seed 42 --count 12 --output /tmp/t1d-synthetic-phase02.json`; the command refuses an existing output and does not connect to any database. Default authentication still denies all patient routes.

If this local filesystem produces duplicate generated `.next` files, remove only `apps/web/.next` and rerun build/typecheck. If editable Python installation cannot resolve the package, reinstall `t1d-api` with `uv sync --frozen --all-packages --no-editable --reinstall-package t1d-api --cache-dir .uv-cache`; do not weaken tests or type checking. Linux CI starts from a clean checkout/environment. No external datasets or Phase 03 services are needed.

## Phase 03 local vision checks

The normal frozen workspace installs the lightweight `t1d-vision` base package; it does not install Torch extras or download food/ImageNet data. Run `python scripts/validate_vision_proposal.py`, the existing unit/database suites, shared-contract checks and web lint/typecheck/test/build. `/vision` is a scoped ephemeral research tester, with deny-all authentication and no evaluated model by default. Positive tests use authored images/reference tensors and test-only identities/providers. See [inference limits](vision-inference.md), [cloud-first proposal](vision-cloud-workflow.md) and [partial review](phase-03-review.md). Do not start a cloud job, transfer a corpus, set a serving artifact root or promote a model from these checks alone.
