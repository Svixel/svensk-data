# SCB PxWebApi v2 Reference

Raw demographic and education data for Sweden.

| | |
|---|---|
| Base URL | `https://statistikdatabasen.scb.se/api/v2/` |
| Docs | https://www.pxtools.net/PxWebApi/documentation/user-guide/ |
| OpenAPI | https://github.com/PxTools/PxApiSpecs/blob/master/PxAPI-2.yml |
| Limits | 30 req/10s, 150k cells/request |
| Auth | None |
| License | CC0 |
| Formats | json-stat2 (default), csv, px, xlsx, html, parquet |
| Languages | `lang=sv` (broader), `lang=en` |

## Core Endpoints

| Endpoint | Description |
|---|---|
| `GET /tables?lang=sv&query=<term>&pageSize=N` | Search tables |
| `GET /tables/{ID}?lang=sv` | Table info |
| `GET /tables/{ID}/metadata?lang=sv` | Variables, valid values |
| `GET /tables/{ID}/data?lang=sv&outputFormat=json-stat2` | Fetch data (GET) |
| `POST /tables/{ID}/data?lang=sv&outputFormat=json-stat2` | Fetch data (POST) |

## Query Syntax

### GET

```
GET /tables/{ID}/data?lang=sv
  &valueCodes[Region]=0180,0114
  &valueCodes[UtbildningsNiva]=*
  &valueCodes[Kon]=1,2
  &valueCodes[Tid]=2024
  &outputFormat=json-stat2
```

### POST

```json
{
  "selection": [
    {"variableCode": "Region", "valueCodes": ["0180"]},
    {"variableCode": "UtbildningsNiva", "valueCodes": ["*"]},
    {"variableCode": "Kon", "valueCodes": ["1","2"]},
    {"variableCode": "Tid", "valueCodes": ["2024"]}
  ],
  "placement": {
    "heading": ["ContentsCode", "Tid"],
    "stub": ["Region", "UtbildningsNiva"]
  }
}
```

### Selection Expressions

| Expression | Example | Meaning |
|---|---|---|
| `*` | All values | Everything |
| `01*` | Wildcard start | Codes starting with "01" |
| `*80` | Wildcard end | Codes ending with "80" |
| `?` | `20?4` | Single char mask (2014, 2024) |
| `range(start,end)` | `range(2020,2024)` | Inclusive range |
| `from(value)` | `from(2020)` | 2020 onwards |
| `to(value)` | `to(2020)` | Up to 2020 |
| `top(n)` | `top(5)` | First 5 values |
| `bottom(n)` | `bottom(3)` | Last 3 values |

### CSV params

`outputFormatParams=usecodesandtexts,separatorsemicolon`

## Key Education Tables (Subject Area UF)

| Table ID | Description | Period |
|---|---|---|
| TAB4320 | Population 16-95+ by region, education level, age, sex | 2008-2024 |
| TAB3981 | Population 16-74 by region, education level, age, sex | 1985-2024 |
| TAB6534 | Population 25-65 by DeSO area (~9800) and education level | 2024 |
| TAB1804 | Eligible for gymnasium/hogskola by municipality | 1997-2023 |
| TAB5787 | Education costs by school type | 2007-2024 |
| TAB5725 | Gymnasium/hogskola eligibility by RegSO area | 2007-2023 |

### Education Sub-Areas

| Code | Description |
|---|---|
| UF0104 | Grundskolan: elever (1997-2006 only) |
| UF0117 | Forskoleverksamhet och skolbarnsomsorg |
| UF0503 | Employment/income after education |
| UF0506 | Population education level (key area) |
| UF0514 | Education system costs |
| UF0542 | Transition upper secondary to post-secondary |
| UF0701 | Yrkeshogskolan (higher vocational) |

## Variable Reference

### Region codes
- `00` = Riket (whole country)
- 2-digit = county/lan (e.g., `01` = Stockholms lan)
- 4-digit = municipality (e.g., `0180` = Stockholm)
- DeSO = sub-municipality (~9800 areas, in TAB6534)

### Utbildningsniva (Education level)

| Code | Level |
|---|---|
| 1 | Primary < 9 years |
| 2 | Primary 9-10 years |
| 3 | Upper secondary, <=2 years |
| 4 | Upper secondary, 3 years |
| 5 | Post-secondary, <3 years |
| 6 | Post-secondary, 3+ years |
| 7 | Post-graduate |
| US | No information |

### Kon (Sex)
`1` = male, `2` = female. Some tables: `5` = boys, `6` = girls.

### Skolform (School type in TAB5787)
`010` forskola, `040` grundskola, `080` gymnasieskola, `090` hogskola, `100` komvux

## Notes

- GET URL max ~2100 chars. Use POST for large selections.
- 429 error = too many requests. 403 = too many cells.
- Variables with `elimination: true` can be omitted (auto-aggregated).
- UF0104 grundskola tables only cover 1997-2006. Recent school data from Skolverket directly.
