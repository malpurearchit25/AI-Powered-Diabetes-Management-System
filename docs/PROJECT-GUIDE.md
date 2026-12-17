# Project guide

Use [the quick start](../README.md) to run the application. The table below maps the twelve phases to their implementation and supporting evidence. It describes where work lives. See [engineering status](final-engineering-closure.md) for acceptance limits.

| Phase | Code or specification | What to inspect |
| --- | --- | --- |
| 00 · Architecture | [Five tiers](architecture-v2.md) | [Requirements](requirements-v2.md) and [decisions](decisions/README.md) |
| 01 · Foundation | [API startup](../apps/api/src/t1d_api/app.py) and [web home](../apps/web/src/app/page.tsx) | [Local setup](local-development.md) |
| 02 · Patient data | [Events](../apps/api/src/t1d_api/data/), [revisions](../apps/api/src/t1d_api/milestone_d/) and [migrations](../infrastructure/migrations/) | [Synthetic CGM fixture](../tests/fixtures/milestone-d/synthetic-libre-history.csv) |
| 03 · Food recognition | [Vision service](../services/vision/) | [Inference boundaries](vision-inference.md) |
| 04 · Nutrition | [Nutrition calculations](../apps/api/src/t1d_api/nutrition/) | [Portion and meal contracts](../apps/api/src/t1d_api/milestone_d/contracts.py) |
| 05 · Metabolic memory | [Meal retrieval](../phases/phase-05-memory/) and [saved snapshots](../apps/api/src/t1d_api/memory_snapshots.py) | [Retrieval evaluation](../phases/research_qualification/advanced/memory/) |
| 06 · Forecasting | [Offline models](../phases/phase-06-forecasting/src/t1d_forecasting/) and [synthetic API](../apps/api/src/t1d_api/synthetic_forecast/) | [Model card](../phases/research_qualification/forecast/MODEL_CARD.md) and [transfer experiments](../phases/research_qualification/advanced/forecast/) |
| 07 · Personalization | [Adaptation experiments](../phases/phase-07-personalization/) and [candidate journal](../apps/api/src/t1d_api/personalization_store.py) | [Personalization results](../phases/research_qualification/advanced/personalization/) |
| 08 · Research safety | [Offline checks](../phases/phase-08-safety/) and [protocols](../apps/api/src/t1d_api/research_protocols.py) | [Safety evaluation](../phases/research_qualification/safety/) |
| 09 · Interface | [Browser preview](../apps/web/src/components/research-workspace.tsx) and [connected workspace](../apps/web/src/components/milestone-d-workspace.tsx) | [Demo walkthrough](final-demo-runbook.md) |
| 10 · Integration | [Launcher](../scripts/academic_demo.py) and [service tests](../tests/integration/) | [Installation checks](final-installation-guide.md) |
| 11 · Evaluation | [Research protocols](../phases/research_qualification/) | [Results](../phases/research_qualification/advanced/) and [manuscript](../phases/research_qualification/advanced/paper/MANUSCRIPT.md) |

## Follow one meal through the connected demo

1. The researcher confirms a food and a measured portion. The API saves the meal revision and its nutrition references.
2. Memory retrieval checks access and the observation cutoff before returning comparable historical meals. The snapshot identifies the evidence used.
3. The forecast panel runs a separate synthetic experiment. Its report identifies the inputs and shows uncertainty or the reason a result was withheld.

The [offline studies](../phases/research_qualification/advanced/) evaluate separate research models. Their metrics do not describe live performance of the demo.

## Repository history

Use `main` for the integrated application. The [import record](REPOSITORY-PROVENANCE.md) identifies the source commits and earlier work preserved as `archive/` tags. [Older reports](README.md#earlier-checkpoints) retain their original scope.
