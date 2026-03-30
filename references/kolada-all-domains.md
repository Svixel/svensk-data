# Kolada API -- All Domains (Non-Education)

Same API, same call pattern as education KPIs. ~5000+ KPIs across 109 groups.

```
GET https://api.kolada.se/v2/data/kpi/{kpi_id}/municipality/{muni_id}/year/{year}
GET https://api.kolada.se/v2/kpi_groups                    # list all groups
GET https://api.kolada.se/v2/kpi_groups/{group_id}         # group members
```

---

## 1. Aldreomsorg / Elderly Care (~272 KPIs)

| KPI ID | Description |
|---|---|
| `N20011` | Net cost elderly+disability care (SoL, LSS, SFB), kr/inv |
| `N20891` | 65+ in special housing or with home care, % |
| `N20508` | Family satisfaction with home care cooperation |
| `N00533` | Citizens survey: elderly care works well, % |
| `N20509` | Caseload per home care contact person |

Search: `aldreomsorg`, `hemtjanst`, `sarskilt boende`

## 2. Funktionsnedsattning & LSS / Disability Services (~291 KPIs)

| KPI ID | Description |
|---|---|
| `N20001` | Cost elderly+disability (SoL, LSS, SFB), kr/inv |
| `N03064` | LSS equalization, kr/inv |
| `N00535` | Citizens survey: disability services work well, % |
| `N04131` | LSS purchased from public providers, % |
| `N04132` | LSS purchased from private providers, % |

Search: `funktionsnedsattning`, `LSS`

## 3. Ekonomi / Municipal Finance (~216 KPIs)

| KPI ID | Description |
|---|---|
| `N00096` | Net cost core operations, kr/inv |
| `N00370` | Economic sustainability index |
| `N03031` | Net costs as share of tax+grants, % |
| `N00003` | Staff costs, kr/inv |
| `N01710` | Welfare recipients count |

Search: `ekonomi`, `nettokostnad`, `finansiella`

## 4. Socialt arbete / Social Services (~44 KPIs)

| KPI ID | Description |
|---|---|
| `N00536` | Citizens survey: social services support works well |
| `N04144` | IFO purchased from public providers, % |
| `N30020` | IFO purchased total, % |
| `N30221` | Monthly-salaried IFO staff, count |

Search: `socialtjanst`, `IFO`, `ekonomiskt bistand`

## 5. Befolkning / Population (~46 KPIs)

| KPI ID | Description |
|---|---|
| `N01958` | Population change last 5 years, % |
| `N01963` | Population change since previous year, % |
| `N02012` | Population change since previous year, count |
| `N02014` | Population change age 1-5, % |
| `N02016` | Population change age 80+, % |

Search: `befolkning`, `befolkningsforandring`

## 6. Miljo / Environment & Sustainability (~130 KPIs)

| KPI ID | Description |
|---|---|
| `N00302` | Environmental quality municipal index |
| `N00371` | Environmental sustainability index |
| `N00526` | VOC emissions to air, tonnes NMVOC |
| `N85042` | Total water usage, m3/capita |
| `N45015` | Net cost waste management, kr/inv |

Search: `miljo`, `avfall`, `energi`, `hallbarhet`

## 7. Vatten & Avlopp / Water & Sewage (~24 KPIs)

| KPI ID | Description |
|---|---|
| `N45014` | Net cost water supply + sewage, kr/inv |
| `N45040` | Investment water+sewage, kr/inv |
| `N45924` | Water+sewage fee incl VAT, kr/sqm (Nils Holgersson) |
| `N00638` | Citizens survey: drinking water access |

Search: `vatten`, `avlopp`

## 8. Bostad / Housing (~204 KPIs)

| KPI ID | Description |
|---|---|
| `N00306` | Housing municipal index |
| `N07410` | New housing in public transit areas, % |
| `N00556` | Citizens survey: employment within reasonable distance |
| `N03166` | Investment in business+housing, kr/inv |
| `N00561` | Citizens survey: grocery stores near housing |

Search: `bostad`, `bostadsforsorjning`

## 9. Kultur & Fritid / Culture & Leisure (~255 KPIs)

| KPI ID | Description |
|---|---|
| `N09801` | Library loans per capita |
| `N09026` | Library net cost, kr/inv |
| `N03163` | Investment in culture+leisure, kr/inv |
| `N00593` | Citizens survey: local culture/entertainment is good |
| `N09035` | Library staff per 10,000 inhabitants |

Search: `kultur`, `bibliotek`, `fritid`

## 10. Trygghet / Safety & Security (~25 KPIs)

| KPI ID | Description |
|---|---|
| `N00301` | Safety municipal index |
| `N07609` | NTU: perceived unsafety at night outdoors |
| `N07009` | Rescue service cost, kr/inv |
| `U07442` | Rescue service response time, median minutes |
| `N00629` | Citizens survey: rescue service works well |

Search: `trygghet`, `raddningstjanst`, `sakerhet`

## 11. Personal / Municipal Staff & HR (~343 KPIs)

| KPI ID | Description |
|---|---|
| `N00003` | Total staff costs, kr/inv |
| `N00071` | Monthly-salaried permanent staff count |
| `N00060` | Management staff count |
| `N00066` | Kitchen/meal staff count |
| `N00067` | Cleaning staff count |

Search: `personal`, `medarbetare`, `manadsavlonad`

## 12. Arbetsmarknad / Labour Market (~89 KPIs)

| KPI ID | Description |
|---|---|
| `N02280` | Unemployment 20-64, % |
| `N02281` | Unemployment born in Sweden 20-64, % |
| `N02282` | Unemployment foreign-born 20-64, % |
| `N02285` | Labour force participation 20-64, % |
| `N18601` | Youth established on labour market 2yr after gymnasium, % |

Search: `arbetsmarknad`, `arbetsloshet`, `sysselsattning`

## 13. Halso- och Sjukvard / Healthcare (~261 KPIs, region-level)

| KPI ID | Description |
|---|---|
| `N71000` | Primary care cost (excl drugs), kr/inv |
| `N70057` | Healthcare cost excl dental, kr/inv |
| `N01464` | 16-84yr who avoided dental care for economic reasons, % |
| `N63219` | Primary care from private providers, % |
| `N20897` | 65+ receiving municipal healthcare, % |

Search: `sjukvard`, `primarvard`, `tandvard`

## 14. Infrastruktur / Infrastructure & Transport (~52 KPIs)

| KPI ID | Description |
|---|---|
| `N00157` | Standard cost infrastructure+protection, kr/inv |
| `N60404` | Public transit trips per capita |
| `N07418` | Population in transit-accessible areas, % |
| `N03162` | Investment in infrastructure, kr/inv |

Search: `infrastruktur`, `kollektivtrafik`, `gator`

## 15. Naringsliv / Business (~10 KPIs)

| KPI ID | Description |
|---|---|
| `N02205` | Employed in private sector (by workplace location), % |
| `N40003` | Business promotion cost, kr/inv |
| `N00125` | Total wage sum (daytime population), MSEK |

Search: `naringsliv`, `foretagande`

## 16. Demokrati / Democracy & Gender Equality (~6 KPIs)

| KPI ID | Description |
|---|---|
| `N00300` | Civic engagement+democratic participation index |
| `N00311` | Same index, women |
| `N00322` | Same index, men |

Search: `demokrati`, `jamstalldhet`

## Cross-cutting Groups

| Group | Description |
|---|---|
| Medborgarindex | Citizen survey composite indices |
| Agenda 2030 | SDG tracking across all 17 goals |
| Valfardsteknik | Welfare technology adoption |
| Maluppfyllelse | Goal achievement by sector |
