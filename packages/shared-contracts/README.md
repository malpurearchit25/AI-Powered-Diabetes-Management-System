# Shared API contracts

The [exporter](../../scripts/export_contracts.py) selects Python models and generates [JSON Schema](schema.json) and [TypeScript types](index.ts) for the web application. The selection covers health and session responses, event receipts, vision, meal and profile revisions, memory snapshots, synthetic forecasts and personalization records.

## After changing a contract

Update the authoritative Python model first. If the web application needs a new type, include it in the exporter's model list. From the repository root, regenerate both files and verify them together.

```sh
uv run --frozen --no-sync python scripts/export_contracts.py
uv run --frozen --no-sync python scripts/export_contracts.py --check
npm run typecheck
```

Use only the `--check` command to verify an existing checkout without writing files. The exporter rejects unsupported schema constructs. Review the generated diff with the source model and [contract tests](../../tests/test_contracts.py).
