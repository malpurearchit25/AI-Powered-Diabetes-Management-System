# Contributing

Use the [project guide](docs/PROJECT-GUIDE.md) to locate a phase and its tests. Start from `main` and keep each change focused on one phase. Check [ownership](docs/developer-ownership.md) before editing shared contracts or another team's module.

## Before making a change

1. Review the [architecture](docs/architecture-v2.md), [roadmap](docs/roadmap-v2.md), [requirements](docs/requirements-v2.md) and relevant [decisions](docs/decisions/README.md). The [original design](docs/architecture.md) and [phase definitions](docs/roadmap.md) document earlier contracts.
2. Identify the files, affected interfaces and tests. Preserve compatibility with existing contracts and document any approved changes.
3. Obtain explicit approval for shared architecture changes and record the decision. Changes to clinical safety policies, dosage logic or deployment settings require human approval before implementation.

## Implementation

- Keep presentation, API, domain logic, persistence, training and inference separate. Use typed Python, Pydantic validation, strict TypeScript and structured errors.
- Record the purpose, exact version, license review and compatibility evidence for each new dependency. Keep generated types in sync with the [Python models](packages/shared-contracts/README.md).
- Use synthetic fixtures. Keep credentials, patient identifiers, health records, source datasets and restricted model weights out of Git. Document the provenance, license and permitted uses of research data.
- Limit access to the necessary scope. Protect stored and transmitted information, respect retention limits and preserve auditability. Keep sensitive data out of logs.
- Preserve unrelated work. Get explicit permission before deleting user data, committing, pushing or changing Git remotes.

## Clinical safety boundaries

This academic prototype is for research and education. It has no authority to prescribe treatment or administer insulin.

- Keep forecasts separate from clinical decisions. Experimental model outputs cannot override deterministic checks, recommend doses to patients or change treatment settings.
- Validate units, timestamps, ranges, freshness and missingness. Withhold results when evidence is unreliable. Never infer missing carbohydrate amounts, glucose units, sensitivity factors, insulin-to-carbohydrate ratios, active insulin or target glucose.
- Insulin estimates require a separately approved research protocol, investigational labeling, uncertainty, assumptions, missing-data warnings and qualified clinician review. Keep emergency messaging conservative and direct users to established clinical or emergency services.
- Document model limitations, evaluation datasets, subgroup performance and human oversight. Review applicable privacy and regulatory requirements before considering real-world use. Software tests alone cannot establish clinical safety or regulatory compliance.

See [safety and privacy](docs/safety-and-privacy.md) for the underlying requirements. The [V2 adoption record](docs/decisions/v2-owner-adoption-2026-12-07.md) approves the planning baseline. Check subsequent authorizations for implementation, integration, acquisition, training, simulation and deployment.

## Review checklist

- Include the phase, changed files, behavior, risks, open questions and relevant decision records.
- Run [the applicable checks](tests/README.md) and report the commands, outcomes, failures and skips. Add deterministic tests for new behavior. Clinical features require unit, integration and safety regression coverage. Preserve failing assertions until their cause is resolved.
- Request independent review under the [development standards](docs/development-standards.md). A phase requires its deliverables, acceptance evidence, passing checks, documented limits and resolution of blocking issues. The project owner approves phase progression.
