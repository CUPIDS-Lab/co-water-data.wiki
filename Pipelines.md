# Pipelines

Beyond the source catalog, the Hub hosts self-contained **data-liberation pipelines** under `pipelines/<name>/` in the repository. Each one liberates a single dataset from public agency APIs into a tidy, documented CSV that a newsroom and researchers can actually use and cite. Every pipeline is independent and individually tested, ships a Harvard Dataverse deposit kit, and runs on a monthly CI refresh.

## Reservoir storage — built

[`pipelines/reservoir-storage/`](https://github.com/CUPIDS-Lab/co-environmental-data/tree/main/pipelines/reservoir-storage) (issue [#9](https://github.com/CUPIDS-Lab/co-environmental-data/issues/9)) liberates Colorado **reservoir storage** — water volume, pool elevation, and releases — from two public APIs:

- **CO DWR / CDSS** — statewide telemetry (118 major reservoirs).
- **USBR Reclamation RISE** — federal and Colorado-Big Thompson reservoirs (17 reservoirs).

It pulls each reservoir's **full history** (back to the 1960s–80s for the major ones), tidies it to one row per reservoir/date/variable, records where every value came from, documents the cross-source caveats that matter (vertical datum, capacity baseline), and writes a single CSV. Northern Water turned out to publish only spatial boundaries — no storage — so the reservoirs it operates are sourced from RISE instead.

To run it, open `pipelines/reservoir-storage/notebooks/reservoir-pipeline.ipynb` and run it top to bottom; see the pipeline's [README](https://github.com/CUPIDS-Lab/co-environmental-data/blob/main/pipelines/reservoir-storage/README.md) and its [AGENTS.md](https://github.com/CUPIDS-Lab/co-environmental-data/blob/main/pipelines/reservoir-storage/AGENTS.md). Still to do: map the last 3 RISE reservoirs, fill the reconciliation spot-check totals, and make the first (human-reviewed) Dataverse deposit.

## Planned

- **Stream / river flow** ([#10](https://github.com/CUPIDS-Lab/co-environmental-data/issues/10)) and **snowpack / SWE** ([#11](https://github.com/CUPIDS-Lab/co-environmental-data/issues/11)) — the sibling water-data pipelines, stamped out from the reservoir one and inheriting its CI + Dataverse pattern.
