# Project guide

| Phase | Implementation and evidence |
| --- | --- |
| 00 Architecture | [Adopted architecture](architecture-v2.md) and [roadmap](roadmap-v2.md) |
| 01 Foundation | `apps/api/`, `apps/web/` and dependency locks |
| 02 Patient data | `apps/api/src/t1d_api/data/`, `db/`, `milestone_d/` and migrations |
| 03 Food recognition | `services/vision/` and vision integration tests |
| 04 Nutrition | `apps/api/src/t1d_api/nutrition/` and confirmed meal workflows |
| 05 Metabolic memory | `phases/phase-05-memory/` and API memory adapters |
| 06 Forecasting | `phases/phase-06-forecasting/` and API synthetic_forecast module |
| 07 Personalization | `phases/phase-07-personalization/` and application journal |
| 08 Safety | `phases/phase-08-safety/` and context/protocol evidence |
| 09 Application | `apps/web/` and [interactive demonstration](final-demo-runbook.md) |
| 10 Integration | [Installation](final-installation-guide.md) and [closure](final-engineering-closure.md) |
| 11 Research evaluation | `phases/research_qualification/` and [manuscript](../phases/research_qualification/advanced/paper/MANUSCRIPT.md) |

Use the final installation and demo documents for the imported integration candidate. Earlier foundation reviews, `final-delivery/` and `pre-release-audit/` retain their original checkpoint scope. Read the commit reference before applying an older finding.

`main` contains the consolidated application and research. Earlier distinct workstreams are preserved under `archive/` tags for historical review. New work should use focused feature branches.

Virtual environments, node_modules, local caches, source datasets and restricted weights stay outside the distributable project. Tracked CSV files contain synthetic fixtures or aggregate metrics. See the [artifact inventory](final-artifact-inventory.md) for external prerequisites.
