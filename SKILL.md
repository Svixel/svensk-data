---
name: swedish-open-data
description: Query free Swedish government APIs for school and education data (Kolada, Skolverket, SCB). Use when fetching Swedish school statistics, municipal KPIs, education metrics, school registry data, curricula, or population education levels. Triggers on mentions of SCB, Skolverket, Kolada, Swedish schools, kommun statistics, meritvarde, betyg, grundskola, gymnasium, or Swedish education data.
---

# Swedish Open Data APIs

Free, no-auth APIs for Swedish school and education data. All CC0 licensed.

## API Selection Guide

| Need | Use | Reference |
|---|---|---|
| School performance KPIs (grades, costs, teachers, satisfaction) | **Kolada** | [references/kolada.md](references/kolada.md) |
| School unit lookup (address, GPS, rector, status) | **Skolverket School Registry** | [references/skolverket.md](references/skolverket.md) |
| Curricula, subjects, courses, grading criteria | **Skolverket Syllabus** | [references/skolverket.md](references/skolverket.md) |
| Study paths, programs, geo-search for schools | **Skolverket Planned Educations** | [references/skolverket.md](references/skolverket.md) |
| Population education levels, raw demographic tables | **SCB PxWebApi v2** | [references/scb.md](references/scb.md) |
| Municipal comparison figures (school-specific) | **Skolverket PxWeb** | [references/skolverket.md](references/skolverket.md) |
| Municipality/county code lookup | Kolada search or reference file | [references/municipalities.md](references/municipalities.md) |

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

| API | Base URL |
|---|---|
| Kolada | `https://api.kolada.se/v2/` |
| Skolverket Syllabus | `https://api.skolverket.se/syllabus/v1/` |
| Skolverket School Registry | `https://api.skolverket.se/skolenhetsregistret/v2/` |
| Skolverket Planned Educations | `https://api.skolverket.se/planned-educations/v3/` |
| Skolverket Susa-navet | `https://api.skolverket.se/susa-navet/` |
| Skolverket PxWeb | `https://statistikdatabasen.skolverket.se/PxWeb/api/v1/sv/Skolverkets_statistikdatabas/` |
| SCB PxWebApi v2 | `https://statistikdatabasen.scb.se/api/v2/` |

## Important Notes

- Kolada is the best single source for school performance comparisons (aggregates Skolverket + SCB + Skolinspektionen)
- SCB grundskola tables (UF0104) only cover 1997-2006. For recent school data, use Skolverket or Kolada
- SCB PxWebApi v2 rate limit: 30 req/10s, max 150k cells/request
- Use `WebFetch` or `curl` via Bash to call these APIs -- they return JSON
- Municipality codes are 4-digit (e.g., `0180` = Stockholm). Look up via Kolada or [references/municipalities.md](references/municipalities.md)
