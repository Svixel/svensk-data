# SCB -- All Subject Areas

Same API, same call pattern for all. 22 subject areas, ~15 active in v2.

```
GET  /tables?lang=sv&query=<term>&pageSize=50    # search
GET  /tables/{ID}/metadata?lang=sv                # variables
POST /tables/{ID}/data?outputFormat=json-stat2     # fetch data
```

## Subject Areas

| Code | Name (SV) | Name (EN) | v2 Active |
|---|---|---|---|
| AM | Arbetsmarknad | Labour market | Yes |
| BE | Befolkning | Population | Yes |
| BO | Boende, byggande, bebyggelse | Housing & construction | Yes |
| EN | Energi | Energy | Yes |
| FM | Finansmarknad | Financial markets | Yes |
| HA | Handel med varor/tjanster | Trade in goods/services | Yes |
| HE | Hushallens ekonomi | Household finances | Yes |
| JO | Jord-/skogsbruk, fiske | Agriculture & forestry | Partial |
| LE | Levnadsforhallanden | Living conditions | Yes |
| ME | Demokrati | Democracy | Yes |
| MI | Miljo | Environment | Yes |
| NR | Nationalrakenskaper | National accounts (GDP) | Yes |
| NV | Naringsverksamhet | Business activities | Yes |
| OE | Offentlig ekonomi | Public finances | Yes |
| PR | Priser och konsumtion | Prices & consumption (CPI) | Yes |
| TK | Transporter/kommunikationer | Transport | Yes |
| UF | Utbildning och forskning | Education & research | Yes |
| AA | Amnesovergripande | General/integration stats | v1 only |
| HS | Halso-/sjukvard | Health (legacy) | v1 only |
| KU | Kultur och fritid | Culture (legacy) | v1 only |
| SO | Socialtjanst | Social services (legacy) | v1 only |

---

## AM -- Labour Market

Employment, wages, labour force surveys, occupational registers.

| Table | Description |
|---|---|
| TAB6769 | LFS older people |
| TAB3657 | Labour cost index |
| TAB4433 | Occupational register |

Search: `arbetsmarknad`, `sysselsattning`, `lon`, `employment`, `wages`

## BE -- Population

Population size, births, deaths, migration, life expectancy, projections.

| Table | Description |
|---|---|
| TAB5006 | Life tables by education |
| TAB4161 | Birth/death/migration projections |
| TAB6654 | Births and deaths by month |

Search: `befolkning`, `population`, `migration`, `fodda`

## BO -- Housing & Construction

Housing stock, building permits, rents, real estate prices.

| Table | Description |
|---|---|
| TAB4196 | Building permits |
| TAB750 | Rented dwellings and rents |
| TAB2139 | Converted dwellings |

Search: `bostad`, `bygglov`, `hyra`, `housing`, `rent`

## EN -- Energy

Electricity production/consumption, prices, fuel, energy balances.

| Table | Description |
|---|---|
| TAB4311 | Non-household electricity prices |
| TAB4310 | Household electricity prices |
| TAB78 | Electricity production and consumption |

Search: `energi`, `el`, `electricity`, `energy`

## FM -- Financial Markets

Balance of payments, financial accounts, portfolio investments.

| Table | Description |
|---|---|
| TAB1223 | Balance of Payments, financial account |
| TAB1226 | Portfolio investments |

Search: `finansmarknad`, `betalningsbalans`, `financial`

## HA -- Trade

Foreign trade, exports, imports by country/commodity.

| Table | Description |
|---|---|
| TAB3666 | Foreign trade economic indicators |
| TAB3195 | Total trade by countries |
| TAB1116 | Exports by commodity group |

Search: `handel`, `export`, `import`, `trade`

## HE -- Household Finances

Income, expenditure, wealth, tax statistics.

| Table | Description |
|---|---|
| TAB4608 | Housing expenditures per household |
| TAB1565 | Household budget survey |
| TAB3601 | Tax reductions |

Search: `hushall`, `inkomst`, `skatt`, `household`, `income`

## LE -- Living Conditions

Living conditions surveys, ICT usage, gender equality, work environment.

| Table | Description |
|---|---|
| TAB2496 | Children's living conditions 10-18 |
| TAB5695 | ICT usage in households |
| TAB5491 | Gender equality - power and influence |

Search: `levnadsforhallanden`, `jamstalldhet`, `living conditions`

## ME -- Democracy

Election results, voter turnout, candidates, citizen surveys.

| Table | Description |
|---|---|
| TAB2784 | EU Parliament election seats |
| TAB2708 | Voting rates, regional council |
| TAB5597 | Municipal council candidates |

Search: `demokrati`, `val`, `election`, `voter`

## MI -- Environment

GHG emissions, air pollutants, water use, protected areas.

| Table | Description |
|---|---|
| TAB1733 | Greenhouse gas emissions |
| TAB553 | Air pollutant emissions |
| TAB4884 | Water use |
| TAB4399 | Protected nature |

Search: `miljo`, `utslapp`, `emissions`, `environment`

## NR -- National Accounts (GDP)

GDP, sector accounts, health accounts, social protection, GRDP.

| Table | Description |
|---|---|
| TAB676 | GDP indicator quarterly |
| TAB443 | GDP indicator monthly |
| TAB3100 | GDP change in volume |
| TAB5935 | Social protection expenditure |
| TAB3141 | Gross Regional Domestic Product |

Search: `BNP`, `GDP`, `nationalrakenskaper`, `national accounts`

## NV -- Business Activities

Structural business stats, ICT in enterprises, innovation surveys.

| Table | Description |
|---|---|
| TAB600 | Enterprise basic data (SBS) |
| TAB338 | ICT usage - meetings via internet |
| TAB6790 | Kind-of-activity units |

Search: `foretag`, `naringsverksamhet`, `enterprise`, `business`

## OE -- Public Finances

Municipal finances, tax revenues, equalization system.

| Table | Description |
|---|---|
| TAB921 | Debited taxes and fees, individuals |
| TAB5973 | Tax revenues and equalization grants |
| TAB2055 | Municipal equalization |

Search: `offentlig ekonomi`, `kommunalekonomi`, `skatt`, `public finance`

## PR -- Prices & Consumption

CPI, CPIF, producer prices, building price index.

| Table | Description |
|---|---|
| TAB5512 | Consumer Price Index (CPI) |
| TAB6593 | CPIF-XE |
| TAB3674 | PPI economic indicators |
| TAB2061 | CPI annual average |

Search: `priser`, `KPI`, `CPI`, `inflation`, `prices`

## TK -- Transport

Registered vehicles, vehicle stock, transport figures.

| Table | Description |
|---|---|
| TAB1277 | Vehicles by type and stock |
| TAB4720 | Key figures, registered vehicles |

Search: `fordon`, `transport`, `vehicles`
