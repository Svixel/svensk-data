# Skolverket APIs Reference

All Skolverket APIs: No auth, CC0 license, JSON responses.

## 1. Syllabus API

Curricula, subjects, courses, grading criteria.

| | |
|---|---|
| Base URL | `https://api.skolverket.se/syllabus` |
| Swagger | https://api.skolverket.se/syllabus/swagger-ui/index.html |
| OpenAPI | `https://api.skolverket.se/syllabus/v3/api-docs` |
| Version | v1.16.0 (stable), v2.0.0.7 (alpha) |

### Endpoints (v1)

| Endpoint | Description |
|---|---|
| `GET /v1/subjects` | List subjects (filter: `schooltype`, `timespan`) |
| `GET /v1/subjects/{code}` | Subject by code (e.g., `MAT`) |
| `GET /v1/subjects/{code}/versions` | All versions of a subject |
| `GET /v1/courses` | List courses |
| `GET /v1/courses/{code}` | Course by code (e.g., `MATMAT01a`) |
| `GET /v1/programs` | List programs |
| `GET /v1/programs/{code}` | Program by code |
| `GET /v1/curriculums` | List curricula (LGR22, GY25) |
| `GET /v1/curriculums/{code}` | Curriculum by code |
| `GET /v1/valuestore/schooltypes` | List school types |
| `GET /v1/valuestore/subjectandcoursecodes` | All subject/course codes |

Returns: courses, central content (HTML), grading criteria per grade (E-A), points, versions.

---

## 2. School Registry API (Skolenhetsregistret)

Every school unit in Sweden. Updated daily.

| | |
|---|---|
| Base URL | `https://api.skolverket.se/skolenhetsregistret` |
| Swagger | https://api.skolverket.se/skolenhetsregistret/swagger-ui/index.html |
| Version | v2 (current) |

### Endpoints (v2)

| Endpoint | Description |
|---|---|
| `GET /v2/school-units/{code}` | Specific school unit |
| `GET /v2/school-units?grading_rights=true` | Units with grading rights |
| `GET /v2/school-units?meta_modified_after=DATE` | Modified since date |
| `GET /v2/organizers/{orgNumber}` | Organizer/principal info |
| `GET /v2/education-providers/{code}` | Education provider |

Response includes: name, status (AKTIV/VILANDEFORKLARD/NEDLAGD), rector, addresses with GPS (WGS84 + SWEREF99), school forms with year ranges, huvudman (Kommunal/Enskild).

---

## 3. Planned Educations API

Study paths, programs, geo-search.

| | |
|---|---|
| Base URL | `https://api.skolverket.se/planned-educations` |
| Swagger | https://api.skolverket.se/planned-educations/swagger-ui/index.html |
| Version | v3 |
| Format | HAL+JSON |
| Content-Type | `application/vnd.skolverket.plannededucations.api.v3.hal+json` |

### Endpoints (v3)

| Endpoint | Description |
|---|---|
| `GET /v3/compact-school-units` | All school units + coordinates (paginated) |
| `GET /v3/school-units` | Detailed, with filters |
| `GET /v3/education-events` | Programs, study paths |
| `GET /v3/adult-education-events` | Komvux, SFI |
| `GET /v3/adult-education-events/areas` | Geographic areas |

Query params: `typeOfSchooling`, `latitude`, `longitude`, `distance`, `coordinateSystemType` (WGS84/SWEREF99), `geographicalAreaCode`, `page`, `size`

---

## 4. Susa-navet API

National education database. All education forms. Delta updates.

| | |
|---|---|
| Base URL | `https://api.skolverket.se/susa-navet` |
| Version | v3.0.1 (beta) |
| Legacy | `api.skolverket.se/susanavet` (until April 2026) |

Covers: grundskola, gymnasieskola, specialskola, sameskola, anpassad variants, yrkeshogskola, universities, Komvux, folk high schools.

Key feature: delta updates for efficient syncing.

---

## 5. PxWeb Statistics Database

Municipal comparison figures. Standard PxWeb v1 API.

| | |
|---|---|
| Base URL | `https://statistikdatabasen.skolverket.se/PxWeb/api/v1/sv/Skolverkets_statistikdatabas` |
| Web UI | https://statistikdatabasen.skolverket.se/PxWeb/pxweb/sv/Skolverkets_statistikdatabas/ |
| Formats | JSON, CSV, XLSX, JSON-stat, PX |

### How to use

1. Browse: `GET <base>/` -- returns top-level categories
2. Drill: `GET <base>/Kommunala_jamforelsetal/Grundskola/Betyg/`
3. Metadata: `GET <base>/.../Grundskola_betyg.px`
4. Query: `POST <base>/.../Grundskola_betyg.px` with JSON body

```json
{
  "query": [
    {"code": "variable", "selection": {"filter": "item", "values": ["0"]}},
    {"code": "level", "selection": {"filter": "item", "values": ["00"]}},
    {"code": "time", "selection": {"filter": "item", "values": ["2023"]}}
  ],
  "response": {"format": "json"}
}
```

Categories: Kommunala jamforelsetal (Forskola, Grundskola, Fritidshem, Gymnasieskola, Komvux) and Underlag for analys (all school forms).

---

## 6. SIRIS Export API (fragile, avoid if possible)

| | |
|---|---|
| Base URL | `https://siris.skolverket.se/siris/reports/export_api/runexport/` |
| Auth | Token from SIRIS web UI (pToken param) |
| Formats | CSV, XLS, XML |

Not formally documented. Tokens obtained through SIRIS web interface. School-level stats confidential since Sept 2020 -- only national/municipal aggregates published.

Params: `pFormat`, `pExportID`, `pAr`, `pLan`, `pKommun`, `pVerkform`, `pToken`, `pFlikar`
