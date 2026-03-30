<p align="center">
  <img src="banner.jpg" alt="svensk-data banner" width="100%" />
</p>

<h1 align="center">svensk-data</h1>

<p align="center">
  <strong>A Claude Code skill for querying free Swedish government open data APIs</strong>
  <br />
  <em>School stats, municipal KPIs, curricula, and more -- all free, no auth, CC0 licensed</em>
</p>

<p align="center">
  <a href="#apis">APIs</a> &bull;
  <a href="#install">Install</a> &bull;
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#whats-inside">What's Inside</a> &bull;
  <a href="#contributing">Contributing</a>
</p>

---

## APIs

All APIs are **free**, require **no authentication**, and use **CC0** (public domain) licensing.

| API | What you get | Base URL |
|-----|-------------|----------|
| **Kolada** | 600+ municipal KPIs (grades, costs, teachers, satisfaction) | `api.kolada.se/v2/` |
| **Skolverket Syllabus** | Curricula, subjects, courses, grading criteria | `api.skolverket.se/syllabus/v1/` |
| **Skolverket School Registry** | Every school in Sweden (address, GPS, rector, status) | `api.skolverket.se/skolenhetsregistret/v2/` |
| **Skolverket Planned Education** | Study paths, programs, geo-search | `api.skolverket.se/planned-educations/v3/` |
| **Skolverket Susa-navet** | National education database, all school forms | `api.skolverket.se/susa-navet/` |
| **Skolverket PxWeb** | Municipal comparison figures | `statistikdatabasen.skolverket.se/PxWeb/api/v1/` |
| **SCB PxWebApi v2** | Raw population & education demographics | `statistikdatabasen.scb.se/api/v2/` |

## Install

Drop the `swedish-open-data` folder into your Claude Code skills directory:

```
~/.claude/skills/swedish-open-data/
```

Or clone this repo directly:

```bash
git clone https://github.com/Svixel/svensk-data.git ~/.claude/skills/swedish-open-data
```

Claude will automatically pick it up when you mention Swedish data, Skolverket, SCB, Kolada, or related keywords.

## Quick Start

Once installed, just ask Claude things like:

- *"Get me the average merit value for Stockholm schools"*
- *"Look up school unit 90561266"*
- *"What's the teacher-to-student ratio in Gothenburg?"*
- *"Search SCB for education tables"*
- *"How many KPIs does Kolada have for grundskola?"*

Claude knows which API to hit, what KPI IDs to use, and how to format the calls.

### Example: School KPIs for a municipality

```bash
# Find the municipality code
curl "https://api.kolada.se/v2/municipality?title=stockholm"

# Fetch merit value + teacher density + teacher qualifications
curl "https://api.kolada.se/v2/data/kpi/N15504,N15033,N15813/municipality/0180/year/2023"
```

### Example: Look up a school

```bash
curl -H "Accept: application/json" \
  "https://api.skolverket.se/skolenhetsregistret/v2/school-units/90561266"
```

## What's Inside

```
swedish-open-data/
  SKILL.md                       # Main skill file (API selection guide + quick start)
  references/
    kolada.md                    # Full Kolada API reference + 50+ KPI IDs
    skolverket.md                # All 6 Skolverket APIs documented
    scb.md                       # SCB PxWebApi v2 query syntax + education tables
    municipalities.md            # Municipality & county code lookup
```

The skill uses **progressive disclosure** -- SKILL.md gives Claude the routing logic and most-used KPIs, and it loads the detailed reference files only when needed for a specific API.

## Key KPI Cheat Sheet

| Kolada ID | What it measures |
|-----------|-----------------|
| `N15504` | Merit value year 9 (avg 17 subjects) |
| `N15033` | Pupils per teacher ratio |
| `N15813` | % teachers with legitimation |
| `N15006` | Cost per student (kr/elev) |
| `N15659` | Year 8 student satisfaction % |
| `N17473` | Gymnasium university eligibility % |

## Roadmap

- [ ] Add non-education domains (SMHI weather, Trafikverket transport, Bolagsverket companies, etc.)
- [ ] Expand SCB reference to cover all subject areas
- [ ] Add Kolada KPIs for elderly care, social services, environment, economy
- [ ] More municipality codes and DeSO area references

## Contributing

Found a missing API or wrong endpoint? PRs welcome. The reference files are just markdown -- easy to update.

## License

CC0 -- just like the data itself. Do whatever you want with it.

---

<p align="center">
  Made by <strong>PlagiatOS</strong> with vibes and Swedish government data
</p>
