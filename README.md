# US Data Centers by State: Counts, Power and the Largest AI Campuses

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23557980.svg)](https://doi.org/10.5281/zenodo.23557980)

How many data centers each US state has, how many more are being built or planned, how much power they publish, and which AI campuses draw the most electricity today. Version 2026.12.20 has four tables:

| File | Rows | What it answers |
|---|---|---|
| `data-centers-by-state.csv` | 53 (US, 50 states, DC, Puerto Rico) | How many data centers are operating, under construction, planned and paused in each state, and the power each stage publishes (dcmap.us, 4 December 2026) |
| `largest-ai-data-centers-us.csv` | 79 campuses | Which AI campuses draw the most power today, when each first drew power, what each plans to reach, and how many US homes use as much electricity (Epoch AI, read 19 December 2026) |
| `ai-data-center-power-timelines-us.csv` | 482 points | How each of those campuses' IT and total power has grown, and is expected to grow, date by date (Epoch AI) |
| `us-data-centers.csv` / `.json` | 128 | Every published count we could verify, side by side: Data Center Map via Pew, dcmap.us, Visual Capitalist, Census County Business Patterns, JLARC, plus EPRI and LBNL electricity figures and Virginia power, water, bill and jobs figures (compiled 22 October 2026, unchanged in this version) |

`home-electricity-basis.json` holds the household figure behind the homes column, and `datapackage.json` describes every column in machine-readable form (Frictionless Data Package).

The same figures, refreshed every week and explained, are on [Data Centers by State](https://greencalculus.com/data/data-centers-by-state/). This deposit is a frozen copy for citing; the concept DOI above always resolves to the newest version.

## Headline (December 2026)

- **3,175 operating US data centers**, with 427 under construction and 1,238 planned, so 4,840 in all; another 99 are paused (dcmap.us, 4 December 2026).
- **Texas has the most operating (314) and Virginia the most in total (591).** Texas also leads on power: 10.5 GW operating and 96 GW under construction or planned.
- **The pipeline dwarfs what runs today.** Operating sites publish 48.8 GW; projects under construction or planned publish 375.5 GW, 7.7 times as much. Only 38.9% of entries publish any power figure, and planned figures are what developers announce.
- **Only two AI campuses draw 1,000 MW or more of IT power today:** Colossus 2 in Memphis, Tennessee (1,246 MW IT, 1,680 MW total) and the Anthropic-Amazon campus in New Carlisle, Indiana (1,037 MW IT). Fifteen plan to pass 1,000 MW of total power.
- **Colossus 2 uses as much electricity as about 1.4 million US homes** if it runs at full power all year, against a typical home's 10,621 kWh a year (EIA-861M, October 2025 to September 2026).

## Columns

### `data-centers-by-state.csv`

| Column | Meaning |
|---|---|
| `state`, `state_name` | Two-letter code (`US` for the national row) and name |
| `operating`, `under_construction`, `planned`, `paused` | Entries in each stage, as dcmap.us publishes them |
| `operating_and_pipeline` | Operating + under construction + planned (paused left out, as dcmap.us does) |
| `operating_mw`, `under_construction_mw`, `planned_mw` | Reported or announced power for entries that publish one, MW |
| `pipeline_mw` | Under construction + planned, MW (our sum) |
| `pipeline_to_operating_ratio` | `pipeline_mw` / `operating_mw` (our calculation; blank where nothing operating publishes power) |
| `share_with_power_figure_pct` | Share of the state's entries that publish a power figure |
| `as_of`, `retrieved` | Date dcmap.us's state figures describe; date we read them |
| `source`, `source_url` | dcmap.us and the state's page there, with county totals and a map |

### `largest-ai-data-centers-us.csv`

| Column | Meaning |
|---|---|
| `rank` | Order by IT power now, then by planned power |
| `campus`, `owner`, `state`, `town` | As Epoch AI names them |
| `it_power_mw_now` | Power the servers can draw today, MW (Epoch's estimate) |
| `total_power_mw_now` | IT plus cooling and the rest of the building, MW: what the grid supplies |
| `status` | `running`, `running_and_growing` (more power planned) or `under_construction` |
| `first_power` | First date in Epoch's timeline with IT power above zero |
| `planned_total_power_mw`, `planned_by` | Largest total power in Epoch's timeline, and the date Epoch expects it |
| `us_homes_equivalent_now` | Homes using as much electricity in a year as `total_power_mw_now` drawn every hour, rounded to 1,000 (our calculation; an upper bound) |
| `confidence` | Epoch's confidence in the timeline (`confident`, `likely`, `speculative`; `not stated` where blank) |
| `evidence`, `evidence_url` | The main document Epoch cites for the site |

### `ai-data-center-power-timelines-us.csv`

One row per campus and date: `it_power_mw` and `total_power_mw` from that date. Dates after the retrieval date are Epoch's expectations, not measurements.

## How the figures are made

- **Counts and stage power** are copied from dcmap.us's state totals. dcmap.us builds facility records from company announcements, permits, utility filings and news, and says a campus, a building or a hall can each be one entry. We republish state totals only, never its facility records.
- **Campus power** is Epoch AI's estimate, built from satellite images of each site's cooling equipment and from permits, with a dated timeline per campus. Epoch covers AI data centers chosen mainly for computing capacity, so most colocation and company sites in the state table are not on it.
- **Homes** = MW × 1,000 × 8,760 hours ÷ a typical home's yearly kWh. The home figure is EIA-861M residential sales divided by residential customers, summed over the latest 12 months. Data centers rarely run at full power every hour, so treat the result as the upper end.

## Read before comparing

- **Trackers count different things.** A campus, a building or a hall can each be one entry. JLARC counted about 150 sites but around 340 buildings in Virginia.
- **Planned means different things.** Pew's "planned" includes under construction and land banked; dcmap.us splits under construction from planned.
- **The Census figure is not a count of data centers.** NAICS 518210 establishments are hosting, data processing and cloud businesses, many of them offices.
- **Announced is not built.** Developers have announced campuses of 7 to 8 GW that no estimate from images or permits yet supports; they sit in `planned_mw`, not in Epoch's table.

## Versions

| Version | Date | Change |
|---|---|---|
| 2026.12.20 | 20 December 2026 | Added every state's count by stage and power (dcmap.us), the 79 largest US AI campuses with power timelines (Epoch AI), and a homes equivalent from EIA; the 128-row compiled table is unchanged |
| 2026.10.22 | 22 October 2026 | First release: 128 published counts side by side |

The live page refreshes weekly. A new frozen version is deposited each quarter, or sooner when a source changes how it counts.

## Build

```
python3 build.py
```

Reads the inputs in `sources/` (the dcmap.us state totals, Epoch AI's US campuses as ranked on greencalculus.com, and Census County Business Patterns) and writes every CSV and JSON file here.

## Licence and citation

The compilation is CC BY 4.0. Cite this dataset (see `CITATION.cff`) and the original publisher of any figure you use:

- Epoch AI, "AI data centers", https://epoch.ai/data/data-centers, CC BY 4.0.
- dcmap.us, US Data Center Map, https://dcmap.us/ (state totals, credited).
- US EIA, Form EIA-861M (public domain); US Census Bureau, County Business Patterns 2023 (public domain).

Related GreenCalculus datasets: [Data Center Electricity Use](https://doi.org/10.5281/zenodo.23307541), [Data Center Water Benchmarks](https://doi.org/10.5281/zenodo.23290085), [Data Centre PUE Benchmarks](https://doi.org/10.5281/zenodo.23280657), [US Average Electric Bill](https://doi.org/10.5281/zenodo.24067456).

Corrections: open an issue at https://github.com/greencalculus/us-data-centers-by-state/issues.
