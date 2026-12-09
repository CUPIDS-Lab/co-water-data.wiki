# Colorado Water Data Hub

> **This wiki is a mirror. The [repository](https://github.com/CUPIDS-Lab/co-water-data) is the source of truth.** These pages are generated from its README by `.github/scripts/build_wiki.py`; edits made here are overwritten. Plans and next steps live in the [issues](https://github.com/CUPIDS-Lab/co-water-data/issues) and on the [project board](https://github.com/orgs/CUPIDS-Lab/projects/1).

Colorado's water data is scattered across state and federal websites, and some of it is disappearing. This project collects it into clean, documented tables and keeps them up to date every month. Every number keeps a record of exactly where it came from, so anyone can check it against the original.

It covers three areas: **water supply** (river flow, snowpack, reservoirs, groundwater, drought index), **weather** (temperature, precipitation, snowfall, wind) and **water governance** (water rights, calls, diversions, wells, dams, irrigated land). It also keeps a hand-checked [source catalog](https://github.com/CUPIDS-Lab/co-water-data/blob/main/catalog/README.md), each source rated for how likely it is to disappear or end up behind a login or paywall.

![Diagram: public agencies (Colorado Division of Water Resources, USGS, NRCS, Reclamation, data.colorado.gov) feed three groups of pipelines: water supply, weather and water governance. Shared reference tables translate DWR codes for all three. All three produce tidy tables with provenance and quality checks, bound for Harvard Dataverse.](https://github.com/CUPIDS-Lab/co-water-data/raw/main/docs/diagrams/overview.svg)

## Where things stand (December 2026)

- **Built:** all fourteen pipelines run live and are tested offline in CI. A scheduled job refreshes them every month.
- **Next to publish:** reservoir storage, then streamflow, snowpack and climate stations ([#36](https://github.com/CUPIDS-Lab/co-water-data/issues/36), [#79](https://github.com/CUPIDS-Lab/co-water-data/issues/79)).
- **Waiting on the State's daily download limit:** long backfills, such as hourly telemetry ([#153](https://github.com/CUPIDS-Lab/co-water-data/issues/153)) and full groundwater history ([#155](https://github.com/CUPIDS-Lab/co-water-data/issues/155)), run in batches over many days.
- **Waiting on the agencies:** questions to the Division of Water Resources, such as whether the drought index continues past June 2025 ([#151](https://github.com/CUPIDS-Lab/co-water-data/issues/151)).

The [issues](https://github.com/CUPIDS-Lab/co-water-data/issues) and the [project board](https://github.com/orgs/CUPIDS-Lab/projects/1) are always current; this list is a summary. The project is at maturity level **L4** (collaborative, responsible and accessible), with MIT-licensed open code and open data, from public agency data only.

## Start here

- [README](https://github.com/CUPIDS-Lab/co-water-data#readme): what the project is, how to get the data, how to run a pipeline.
- [Pipelines](Pipelines): the datasets, one line each.
- [CONTRIBUTING](https://github.com/CUPIDS-Lab/co-water-data/blob/main/CONTRIBUTING.md) and [AGENTS.md](https://github.com/CUPIDS-Lab/co-water-data/blob/main/AGENTS.md): how to work here and the rules that never bend.
- [Glossary](https://github.com/CUPIDS-Lab/co-water-data/blob/main/docs/reference/GLOSSARY.md): DWR, CDSS, SWE, WDID and the rest.
- [docs/](https://github.com/CUPIDS-Lab/co-water-data/tree/main/docs): governance, data dictionary, decision log, responsible-data checklists and dated QA records.
