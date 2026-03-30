# Kolada API Reference

Base URL: `https://api.kolada.se/v2/`
Auth: None | License: CC0 | Pagination: max 5000/page, follow `next_page`

## Endpoints

| Endpoint | Description |
|---|---|
| `GET /v2/kpi?title=<term>` | Search KPIs by title (URL-encode Swedish chars) |
| `GET /v2/kpi/<ID>` | Get KPI by ID (comma-separated for multiple) |
| `GET /v2/kpi_groups?title=<term>` | Search KPI groups |
| `GET /v2/municipality?title=<term>` | Search municipalities |
| `GET /v2/municipality/<ID>` | Get municipality by ID |
| `GET /v2/ou?municipality=<ID>&title=<term>` | Search organizational units (individual schools) |
| `GET /v2/data/kpi/<KPI>/municipality/<MUNI>/year/<YEAR>` | Municipal-level data |
| `GET /v2/oudata/kpi/<KPI>/ou/<OU>/year/<YEAR>` | School-level data (only if `has_ou_data: true`) |

All path segments (kpi, municipality, year) are optional. Comma-separated values supported.

## Response Format

```json
{
  "count": 6,
  "values": [
    {
      "kpi": "N15504",
      "municipality": "0180",
      "period": 2023,
      "values": [
        { "gender": "T", "value": 250.0, "status": "" },
        { "gender": "K", "value": 257.1 },
        { "gender": "M", "value": 243.1 }
      ]
    }
  ],
  "next_page": "<URL or null>"
}
```

Gender: `T` = total, `K` = female (kvinnor), `M` = male (man)

## KPI Object Structure

```json
{
  "id": "N15504",
  "title": "Elever i ak. 9, meritvarde lageskommun, genomsnitt (17 amnen)",
  "description": "...",
  "auspices": "T",           // T=total, E=kommunal, P=privat/fristaende
  "has_ou_data": true,
  "is_divided_by_gender": 1,
  "municipality_type": "K",  // K=kommun, L=region/lan
  "operating_area": "Grundskola ak 0-9 inkl forskoleklass",
  "perspective": "Kvalitet och resultat"
}
```

## School KPIs

### Grades / Results (Grundskola)

| KPI ID | Description |
|---|---|
| `N15504` | Merit value year 9, lageskommun, avg (17 subjects) |
| `N15505` | Merit value year 9, kommunala skolor |
| `N15506` | Merit value year 9, fristaende skolor |
| `N15507` | Merit value year 9, hemkommun |
| `N15421` | Eligible for nature/tech gymnasium programs, % |
| `N15424` | Eligible for vocational programs, % |
| `N15428` | Eligible for vocational programs, hemkommun, % |
| `U15415` | SALSA model-calculated merit value (demographics-adjusted) |
| `U15416` | SALSA deviation from expected merit value |

### Costs

| KPI ID | Description |
|---|---|
| `N15006` | Cost grundskola yr 1-9, hemkommun, kr/elev |
| `N15008` | Cost kommunal grundskola yr 1-9, kr/elev |
| `N15009` | Facility cost kommunal grundskola yr 1-9, kr/elev |
| `N15004` | Cost grundskola yr 1-9, hemkommun, kr/inv |
| `N10103` | Cost grundskola F-9, share of total operational cost, % |

### Teachers

| KPI ID | Description |
|---|---|
| `N15033` | Pupils/teacher (FTE) grundskola yr 1-9, lageskommun |
| `N15034` | Pupils/teacher (FTE) kommunal grundskola yr 1-9 |
| `N15035` | Pupils/teacher (FTE) fristaende grundskola yr 1-9 |
| `N15813` | Teachers with legitimation+behorighet, lageskommun, % |
| `N15814` | Teachers with legitimation+behorighet, kommunala skolor, % |
| `N15815` | Teachers with legitimation+behorighet, fristaende skolor, % |
| `N15808` | Total teachers in grundskola, lageskommun, count |
| `N15030` | Teachers with pedagogical degree, grundskola, lageskommun, % |

### Satisfaction (Skolinspektionen surveys)

| KPI ID | Description |
|---|---|
| `N15629` | Year 5 students: satisfied with school, % |
| `N15659` | Year 8 students: satisfied with school, % |
| `N17689` | Gymnasium year 2: satisfied with school, % |
| `N00531` | Citizens survey: grundskolan works well, % |

### Gymnasium

| KPI ID | Description |
|---|---|
| `N17473` | University eligibility within 3 years, hemkommun, % |
| `N17476` | University eligibility within 3 years, lageskommun, % |
| `N17474` | University eligibility, hogskoleforberedande programs, % |
| `N17475` | University eligibility, vocational programs, % |

### Forskola (Preschool)

| KPI ID | Description |
|---|---|
| `N10200` | Children 1-5 in forskola, % of population |
| `N10205` | Cost per child, forskola, kr |
| `N10210` | Staff with pedagogical degree, forskola, % |

### Search Tips

| Search term | Approx KPIs |
|---|---|
| `grundskola` | ~198 |
| `betyg` | ~299 |
| `meritvarde` | ~13 |
| `larare grundskola` | ~25 |
| `forskola` | ~140 |
| `gymnasium` | ~176 |

## Examples

```bash
# Search KPIs
curl "https://api.kolada.se/v2/kpi?title=meritvärde"

# Find municipality
curl "https://api.kolada.se/v2/municipality?title=stockholm"

# Multi-KPI for Stockholm 2022-2023
curl "https://api.kolada.se/v2/data/kpi/N15033,N15813,N15504/municipality/0180/year/2022,2023"

# List schools in a municipality
curl "https://api.kolada.se/v2/ou?municipality=0180&title=grundskola"

# School-level data
curl "https://api.kolada.se/v2/oudata/kpi/N15813/ou/V15E018004201/year/2023"
```
