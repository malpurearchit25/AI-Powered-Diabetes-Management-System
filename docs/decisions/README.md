# Architecture decision records

Start with the [V2 decision register](v2-decision-register.md) and [dated adoption record](v2-owner-adoption-2026-12-07.md). Each record identifies which design choices were accepted and which checks remain open.

## Design history

- [ADR-001: Modular monolith](ADR-001-modular-monolith.md)
- [ADR-002: Database strategy](ADR-002-database-strategy.md)
- [ADR-003: Evidence-based ML model selection](ADR-003-ml-model-selection.md)
- [ADR-004: Safety separation](ADR-004-safety-separation.md)
- [ADR-005: Web-first development](ADR-005-web-first-development.md)
- [ADR-006: Approved isolated Phase 02 TimescaleDB, revisions and RLS](ADR-006-phase02-isolated-timescale-and-rls.md)
- [ADR-007: Ephemeral vision and cloud training](007-ephemeral-vision-and-cloud-training.md)
- [ADR-008: Scoped memory retrieval](008-phase05-research-memory.md)

The [committed replay proposal](proposed-phase05-committed-replay.md) describes the original design under review. Consult the [integrated engineering report](../final-engineering-closure.md) for implementation evidence.

## Template for future records
Use `ADR-NNN-short-title.md`, retaining old records when superseded. Include date and these sections: Status (Proposed, Accepted, Superseded, Rejected), Context, Decision, Alternatives, Rationale, Consequences, Conditions for reconsideration, and verification/approval evidence. Link superseding records in both directions. Shared-architecture changes require explicit approval; record who approved and the relevant evidence without fabricating sign-off.
