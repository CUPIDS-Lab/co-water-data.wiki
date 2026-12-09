# Pipelines

> **This wiki is a mirror. The [repository](https://github.com/CUPIDS-Lab/co-water-data) is the source of truth.** These pages are generated from its README by `.github/scripts/build_wiki.py`; edits made here are overwritten. Plans and next steps live in the [issues](https://github.com/CUPIDS-Lab/co-water-data/issues) and on the [project board](https://github.com/orgs/CUPIDS-Lab/projects/1).

Each pipeline downloads one kind of Colorado water data from a public agency, keeps the raw copy unchanged, cleans it into a tidy table that records where every row came from, and checks the result. They share one library, [`pipelines/_core/`](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/_core/README.md), and a scheduled job reruns them every month. Each pipeline's own README in the repository is the authoritative description of its columns, caveats and how to run it.

| Pipeline | What it measures | Source | Issue |
| --- | --- | --- | --- |
| [streamflow](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/streamflow/README.md) | Daily river flow at about 2,850 gages | USGS, DWR | [#10](https://github.com/CUPIDS-Lab/co-water-data/issues/10) |
| [snowpack](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/snowpack/README.md) | Snow water equivalent and snow depth at 199 SNOTEL and snow-course sites | NRCS | [#11](https://github.com/CUPIDS-Lab/co-water-data/issues/11) |
| [reservoir-storage](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/reservoir-storage/README.md) | Daily storage, elevation and release at 138 reservoirs | DWR, Reclamation | [#9](https://github.com/CUPIDS-Lab/co-water-data/issues/9) |
| [climate-stations](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/climate-stations/README.md) | Daily temperature, precipitation, snow and other weather measures (twelve in all) | DWR | [#44](https://github.com/CUPIDS-Lab/co-water-data/issues/44) |
| [telemetry](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/telemetry/README.md) | Other real-time gage readings: gage height, water temperature, water quality and more. Daily values now; hourly values are a long backfill | DWR | [#100](https://github.com/CUPIDS-Lab/co-water-data/issues/100) |
| [groundwater](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/groundwater/README.md) | Groundwater levels and geophysical well logs | DWR | [#98](https://github.com/CUPIDS-Lab/co-water-data/issues/98) |
| [water-supply-indices](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/water-supply-indices/README.md) | Monthly drought index (SWSI) by basin, and substitute water supply plans | data.colorado.gov | [#102](https://github.com/CUPIDS-Lab/co-water-data/issues/102) |
| [water-rights](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/water-rights/README.md) | Every decreed water right and water-court decision | DWR | [#95](https://github.com/CUPIDS-Lab/co-water-data/issues/95) |
| [admin-calls](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/admin-calls/README.md) | Water calls since 1950 (when senior rights curtailed junior ones), plus a daily archive | DWR | [#96](https://github.com/CUPIDS-Lab/co-water-data/issues/96) |
| [structures](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/structures/README.md) | Ditches, canals and tunnels, and how much water each diverted | DWR | [#97](https://github.com/CUPIDS-Lab/co-water-data/issues/97) |
| [well-permits](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/well-permits/README.md) | Snapshot of every well permit, with personal details removed | DWR, data.colorado.gov | [#99](https://github.com/CUPIDS-Lab/co-water-data/issues/99) |
| [dam-safety](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/dam-safety/README.md) | Dam inventory: hazard class, inspections, storage restrictions | DWR, data.colorado.gov | [#101](https://github.com/CUPIDS-Lab/co-water-data/issues/101) |
| [irrigated-lands](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/irrigated-lands/README.md) | Irrigated parcels by crop and irrigation method, 1936–2025, all seven water divisions | CDSS GIS, DWR | [#103](https://github.com/CUPIDS-Lab/co-water-data/issues/103), [#161](https://github.com/CUPIDS-Lab/co-water-data/issues/161) |
| [dwr-reference](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/dwr-reference/README.md) | Code tables the other DWR datasets join through (divisions, districts, flags) | DWR | [#94](https://github.com/CUPIDS-Lab/co-water-data/issues/94) |

DWR is the Colorado Division of Water Resources; CDSS is its data system. Longer descriptions are in [`pipelines/README.md`](https://github.com/CUPIDS-Lab/co-water-data/blob/main/pipelines/README.md).

![Diagram of every pipeline and the agency it downloads from, with dotted lines where a pipeline looks up codes in the shared DWR reference tables.](https://github.com/CUPIDS-Lab/co-water-data/raw/main/docs/diagrams/pipelines.svg)
