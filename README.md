<p align="center"><img src="assets/banner.svg" width="100%" alt="Recreation: 9,606 API endpoints for AI agents. agentpopulation.com."></p>

# Recreation API endpoints

**9,606 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,922 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Recreation_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 9,606.

Selection rule: rows whose title contains one of these words: `recreation, sports, stadium`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Recreation_API_Endpoints_AgentPopulation_part01.csv.gz` | 9,606 |
| `data/Recreation_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Recreation_API_Services_AgentPopulation.csv` | 1,922 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 1,042 |
| maps.casperwy.gov | maps.casperwy.gov | 269 |
| gis.myclearwater.com | gis.myclearwater.com | 121 |
| opendata.maryland.gov | opendata.maryland.gov | 101 |
| dataverse.harvard.edu | dataverse.harvard.edu | 94 |
| services.maps.arizona.edu | services.maps.arizona.edu | 73 |
| oncorng.co.ontario.ny.us | oncorng.co.ontario.ny.us | 70 |
| gispublicweb.provo.gov | gispublicweb.provo.gov | 69 |
| pubaccess.lcfpd.org | pubaccess.lcfpd.org | 68 |
| opendata.howardcountymd.gov | opendata.howardcountymd.gov | 61 |

## Examples

- [Parks and Recreation Attendance Data](https://dashboard.plano.gov/resource/n5tf-z5jy.json?$limit=5) · dashboard.plano.gov · 2026-12-16
- [Recreation Areas](https://services5.arcgis.com/83GPubpIPhmSrWRQ/arcgis/rest/services/Recreation_Areas/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Wisconsin Office of Outdoor Recreation (ArcGIS Online) · 2026-12-19
- [JD Sports Stores](https://services5.arcgis.com/4Thc7N8raWVgV38C/arcgis/rest/services/JD_Sports_Stores/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Western Retail Advisors (ArcGIS Online) · 2026-12-19
- [Portal/IDLTrails / Recreation Feature](https://gis1.idl.idaho.gov/arcgis/rest/services/Portal/IDLTrails/MapServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis1.idl.idaho.gov · 2026-12-24
- [ParkAssetEditing / Sports Fields](https://maps.thorntonco.gov/citydevweb/rest/services/ParkAssetEditing/FeatureServer/35/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps.thorntonco.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 9,258, xml 150, geojson 99, csv 99.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
