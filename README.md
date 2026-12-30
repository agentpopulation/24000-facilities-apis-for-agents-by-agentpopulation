<p align="center"><img src="assets/banner.svg" width="100%" alt="Public facilities: 24,207 API endpoints for AI agents. agentpopulation.com."></p>

# Public facilities API endpoints

**24,207 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 4,214 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Public_facilities_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 24,207.

Selection rule: rows whose title contains one of these words: `facility, facilities`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Public_facilities_API_Endpoints_AgentPopulation_part01.csv.gz` | 24,207 |
| `data/Public_facilities_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Public_facilities_API_Services_AgentPopulation.csv` | 4,214 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 470 |
| arcgis-central.gis.vt.edu | arcgis-central.gis.vt.edu | 336 |
| gis.troyohio.gov | gis.troyohio.gov | 268 |
| data.cms.gov | data.cms.gov | 232 |
| datacatalog.cookcountyil.gov | datacatalog.cookcountyil.gov | 178 |
| BrisMAP Public (ArcGIS Online) | services2.arcgis.com | 160 |
| opendata.maryland.gov | opendata.maryland.gov | 154 |
| maps.roundrocktexas.gov | maps.roundrocktexas.gov | 140 |
| maps-cartes.ec.gc.ca | maps-cartes.ec.gc.ca | 128 |
| devapps.fehrandpeers.com | devapps.fehrandpeers.com | 118 |

## Examples

- [Solar Facilities](https://data.bloomington.in.gov/resource/2p34-djzp.json?$limit=5) · data.bloomington.in.gov · 2026-12-16
- [\[Superseded\] City Plan 2014 — v37.00–2026 — Airport environs overlay — Aviation](https://services2.arcgis.com/dEKgZETqwmDAh1rP/arcgis/rest/services/s_cp2014_v37_2026_Airport_env_Airport_boundary/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · BrisMAP Public (ArcGIS Online) · 2026-12-19
- [Government Facility old](https://services2.arcgis.com/baoUryRiOxhCY0yb/arcgis/rest/services/LawtonData/FeatureServer/64/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Lawton GIS Division (ArcGIS Online) · 2026-12-19
- [Recreational Facilities](https://services.arcgis.com/YTrxZxmk37qUrxOA/arcgis/rest/services/Map_of_Recreational_Facilities/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization YTrxZxmk37qUrxOA · 2026-12-20
- [SBS/SO\_Town\_Facilities\_Property\_Assessment / Wards](https://maps.oakville.ca/oakgis/rest/services/SBS/SO_Town_Facilities_Property_Assessment/MapServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.oakville.ca · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 23,103, xml 432, geojson 361, csv 310, gbfs 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
