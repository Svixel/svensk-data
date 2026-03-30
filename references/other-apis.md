# Other Swedish Government APIs

All free. Some need a free API key (simple registration).

---

## 1. SMHI -- Weather & Climate

No auth | JSON/XML | [Docs](https://opendata.smhi.se/apidocs/)

| Service | Base URL |
|---|---|
| Met Observations | `https://opendata-download-metobs.smhi.se/api` |
| Met Forecasts | `https://opendata-download-metfcst.smhi.se/api` |
| Hydro Observations | `https://opendata-download-hydroobs.smhi.se/api` |
| Ocean Observations | `https://opendata-download-oceanobs.smhi.se/api` |
| Met Analysis | `https://opendata-download-metanalys.smhi.se/api` |

```bash
# Point forecast by coordinates
GET /api/category/pmp3g/version/2/geotype/point/lon/18.07/lat/59.33/data.json

# Station observations
GET /api/version/latest/parameter/{paramId}/station/{stationId}/period/{period}/data.json
```

HATEOAS-style: navigate from root endpoint down through links.

---

## 2. Trafikverket -- Transport

Free API key required | [Register](https://data.trafikverket.se/) | [Console](https://api.trafikinfo.trafikverket.se/Console)

**Base URL:** `https://api.trafikinfo.trafikverket.se/v2/data.json`

**Method:** POST with XML body

**Data types:** TrainMessage, TrainStation, TrainAnnouncement, RoadCondition, WeatherMeasurepoint, FerryAnnouncement, FerryRoute, Situation, Camera, RoadData (NVDB)

```xml
POST https://api.trafikinfo.trafikverket.se/v2/data.json
<REQUEST>
  <LOGIN authenticationkey="YOUR_KEY"/>
  <QUERY objecttype="TrainAnnouncement" schemaversion="1.9">
    <FILTER>...</FILTER>
  </QUERY>
</REQUEST>
```

---

## 3. Riksbanken -- Exchange Rates & Interest Rates

Optional free key | JSON | [Portal](https://developer.api.riksbank.se/apis)

| Access | Rate Limit |
|---|---|
| No key | 5 req/min, 1000/day |
| Free key | 200 req/min, 30,000/week |

**Base URL:** `https://api.riksbank.se/swea/v1/`

```bash
# Latest observations for a group
GET /Observations/Latest/ByGroup/{groupId}

# Date range for a series
GET /Observations/{seriesId}/{fromDate}/{toDate}

# Cross rate
GET /CrossRates/{seriesId1}/{seriesId2}/{date}

# List all groups/series
GET /Groups
GET /Series
```

Header: `Ocp-Apim-Subscription-Key: {key}`

---

## 4. Polisen -- Police Events

No auth (include User-Agent header) | JSON | [Docs](https://polisen.se/om-polisen/om-webbplatsen/oppna-data/api-over-polisens-handelser/)

**Base URL:** `https://polisen.se/api/`

```bash
GET /api/events                              # 500 most recent
GET /api/events?DateTime=2024-03-05          # by date
GET /api/events?locationname=Stockholm       # by location
GET /api/events?type=Misshandel;Ran          # by type (semicolon-separated)
GET /api/policestations                      # all stations
```

Returns: id, datetime, name, summary, type, url, location (name + GPS center of municipality).

---

## 5. Bolagsverket -- Company Registry

OAuth 2 (free registration) | JSON | [Docs](https://bolagsverket.se/apierochoppnadata.2531.html)

**Valuable Datasets API** (launched Feb 2025): org names, org forms, addresses, SNI codes, annual reports. 60 req/min, no agreement needed.

Registration via WSO2 developer portal.

---

## 6. JobTech / Arbetsformedlingen -- Job Market

Free API key | JSON | [Request key](https://apirequest.jobtechdev.se/) | [Docs](https://jobtechdev.se/en/components)

| API | Base URL |
|---|---|
| JobSearch | `https://jobsearch.api.jobtechdev.se/` |
| JobStream | `https://jobstream.api.jobtechdev.se/` |
| Historical | `https://historical.api.jobtechdev.se/` |
| Taxonomy | `https://taxonomy.api.jobtechdev.se/` |

Header: `api-key: {your_key}`

```bash
GET /snapshot    # all open ads (JobStream)
GET /stream      # latest changes
```

---

## 7. Lantmateriet -- Maps & Geodata

Free API key | WMTS/WMS | [Register](https://opendata.lantmateriet.se/#register) | CC0

**WMTS tiles:** `https://api.lantmateriet.se/open/topowebb-ccby/v1/wmts/token/{TOKEN}/1.0.0/topowebb/default/3857/{z}/{x}/{y}.png`

Products: topographic maps, terrain/height models, aerial photos, property boundaries, place names, admin boundaries.

---

## 8. Valmyndigheten -- Elections

No auth | XML/CSV downloads | [Docs](https://www.val.se/valresultat-och-statistik/statistik-och-data/om-var-oppna-data)

No REST API. Data published as zip files at `https://data.val.se/`. Covers Riksdag, kommun, region elections. Real-time XML on election night.

---

## 9. Socialstyrelsen -- Health Statistics

No auth | PxWeb API (same as SCB) | [Docs](https://www.socialstyrelsen.se/statistik-och-data/statistik/for-utvecklare/)

**Base URL:** `https://sdb.socialstyrelsen.se/` (PxWeb)

Data: causes of death, cancer, in-patient care, pharmaceuticals, abortions, AMI stats, healthcare practitioners.

Same PxWeb query pattern as SCB -- POST with JSON body.

---

## 10. Naturvardsverket -- Environment & Protected Areas

No auth | JSON/GeoJSON | [Docs](https://www.naturvardsverket.se/verktyg-och-tjanster/data-databaser-och-sokregister/)

| Service | Base URL |
|---|---|
| Protected Areas | `https://geodata.naturvardsverket.se/naturvardsregistret/rest/v3/` |
| Natura 2000 | `https://geodata.naturvardsverket.se/n2000/rest/v3/` |
| Open Data Portal | `https://oppnadata.naturvardsverket.se/` |

Air quality data hosted by SMHI (SOS/REST/WFS).

---

## 11. Elpriset Just Nu -- Electricity Prices

No auth | JSON | [Docs](https://www.elprisetjustnu.se/elpris-api)

```bash
GET https://www.elprisetjustnu.se/api/v1/prices/{YEAR}/{MM}-{DD}_{ZONE}.json
```

| Zone | Region |
|---|---|
| SE1 | Lulea (north) |
| SE2 | Sundsvall (central-north) |
| SE3 | Stockholm (central-south) |
| SE4 | Malmo (south) |

Hourly day-ahead spot prices (SEK/kWh + EUR/kWh). Tomorrow's prices after 13:00. Data from ENTSO-E/Nord Pool.
