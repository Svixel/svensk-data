---
name: swedish-open-data
description: Query free Swedish government open data APIs covering schools, municipal KPIs, weather, transport, companies, police events, jobs, health, environment, elections, exchange rates, and electricity prices. Sources include Kolada, Skolverket, SCB, SMHI, Trafikverket, Riksbanken, Polisen, Bolagsverket, JobTech, Lantmateriet, Socialstyrelsen, Naturvardsverket, and more. Use when working with any Swedish public data, statistics, or government APIs.
---

# Swedish Open Data APIs

Free Swedish government APIs. All CC0 or equivalent. Most need no auth.

## API Selection Guide

### Municipal & School Data
| Need | Use | Reference |
|---|---|---|
| School KPIs (grades, costs, teachers) | **Kolada** | [references/kolada.md](references/kolada.md) |
| Non-school municipal KPIs (elderly, economy, environment, health...) | **Kolada** | [references/kolada-all-domains.md](references/kolada-all-domains.md) |
| School unit lookup (address, GPS, rector) | **Skolverket** | [references/skolverket.md](references/skolverket.md) |
| Curricula, subjects, courses | **Skolverket Syllabus** | [references/skolverket.md](references/skolverket.md) |
| Population/demographics, education levels | **SCB PxWebApi v2** | [references/scb.md](references/scb.md) |
| All other SCB data (GDP, CPI, trade, energy, housing...) | **SCB PxWebApi v2** | [references/scb-all-subjects.md](references/scb-all-subjects.md) |
| Municipality/county codes | Kolada or reference file | [references/municipalities.md](references/municipalities.md) |

### Other Government APIs
| Need | Use | Reference |
|---|---|---|
| Weather, forecasts, hydrology | **SMHI** | [references/other-apis.md](references/other-apis.md) |
| Transport, trains, roads, ferries | **Trafikverket** (free key) | [references/other-apis.md](references/other-apis.md) |
| Exchange rates, interest rates | **Riksbanken** | [references/other-apis.md](references/other-apis.md) |
| Police events/incidents | **Polisen** | [references/other-apis.md](references/other-apis.md) |
| Company registry data | **Bolagsverket** (free OAuth) | [references/other-apis.md](references/other-apis.md) |
| Job ads, occupations, labour market | **JobTech** (free key) | [references/other-apis.md](references/other-apis.md) |
| Maps, geodata, aerial photos | **Lantmateriet** (free key) | [references/other-apis.md](references/other-apis.md) |
| Health statistics | **Socialstyrelsen** (PxWeb) | [references/other-apis.md](references/other-apis.md) |
| Protected areas, air quality | **Naturvardsverket** | [references/other-apis.md](references/other-apis.md) |
| Electricity spot prices | **Elpriset Just Nu** | [references/other-apis.md](references/other-apis.md) |
| Election results | **Valmyndigheten** (downloads) | [references/other-apis.md](references/other-apis.md) |

## Quick Start: Common Tasks

### Get school KPIs for a municipality

```bash
# 1. Find municipality code
curl "https://api.kolada.se/v2/municipality?title=stockholm"
# -> "id": "0180"

# 2. Fetch merit value + teacher density + qualifications
curl "https://api.kolada.se/v2/data/kpi/N15504,N15033,N15813/municipality/0180/year/2023"
```

### Look up a school unit

```bash
curl -H "Accept: application/json" \
  "https://api.skolverket.se/skolenhetsregistret/v2/school-units/90561266"
```

### Search SCB education tables

```bash
curl "https://statistikdatabasen.scb.se/api/v2/tables?lang=sv&query=utbildning&pageSize=50"
```

## Key Kolada KPI IDs (most used)

| ID | What |
|---|---|
| `N15504` | Merit value yr 9 (avg 17 subjects) |
| `N15033` | Pupils/teacher ratio |
| `N15813` | % teachers with legitimation |
| `N15006` | Cost per student (kr/elev) |
| `N15659` | Yr 8 student satisfaction % |
| `N17473` | Gymnasium university eligibility % |

For complete KPI lists, search tips, and response formats: read [references/kolada.md](references/kolada.md).

## API Base URLs

| API | Base URL | Auth |
|---|---|---|
| Kolada | `https://api.kolada.se/v2/` | None |
| Skolverket (6 APIs) | `https://api.skolverket.se/...` | None |
| SCB PxWebApi v2 | `https://statistikdatabasen.scb.se/api/v2/` | None |
| SMHI | `https://opendata-download-metobs.smhi.se/api` | None |
| Trafikverket | `https://api.trafikinfo.trafikverket.se/v2/data.json` | Free key |
| Riksbanken | `https://api.riksbank.se/swea/v1/` | Optional key |
| Polisen | `https://polisen.se/api/` | None |
| Bolagsverket | Via WSO2 portal | Free OAuth |
| JobTech | `https://jobsearch.api.jobtechdev.se/` | Free key |
| Lantmateriet | `https://api.lantmateriet.se/open/...` | Free key |
| Socialstyrelsen | `https://sdb.socialstyrelsen.se/` | None |
| Naturvardsverket | `https://geodata.naturvardsverket.se/...` | None |
| Elpriset | `https://www.elprisetjustnu.se/api/v1/prices/` | None |

## Important Notes

- Kolada is the single best source for municipal comparisons (5000+ KPIs across all domains)
- SCB PxWebApi v2 rate limit: 30 req/10s, max 150k cells/request
- Trafikverket uses POST with XML body (unlike the rest which are GET/JSON)
- Municipality codes are 4-digit (e.g., `0180` = Stockholm). Look up via Kolada or [references/municipalities.md](references/municipalities.md)
- Use `WebFetch` or `curl` via Bash to call these APIs
