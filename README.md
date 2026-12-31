<p align="center"><img src="assets/banner.svg" width="100%" alt="dados.pbh.gov.br: 10,872 API endpoints for AI agents. agentpopulation.com."></p>

# dados.pbh.gov.br API endpoints

**10,872 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/dados_pbh_gov_br_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 10,872.

Selection rule: rows of one service, `dados.pbh.gov.br` (https://dados.pbh.gov.br); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/dados_pbh_gov_br_API_Endpoints_AgentPopulation_part01.csv.gz` | 10,872 |
| `data/dados_pbh_gov_br_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/dados_pbh_gov_br_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| dados.pbh.gov.br | dados.pbh.gov.br | 10,872 |

## Examples

- [Autorizações Supressão de Árvores - 01/01/26 à 31/12/26](https://dados.pbh.gov.br/api/3/action/datastore_search?resource_id=d0c379de-ba69-4e02-a2b6-073a54621c57&limit=5) · dados.pbh.gov.br · 2026-12-16
- [Lote Aprovado](https://dados.pbh.gov.br/api/3/action/datastore_search?resource_id=201b2dac-eee2-4200-8b30-4aa17e15c743&limit=5) · dados.pbh.gov.br · 2026-12-16
- [Atrativos Turísticos](https://dados.pbh.gov.br/api/3/action/datastore_search?resource_id=ab4a5a3c-33dd-47bb-abae-e6eaae0ff78c&limit=5) · dados.pbh.gov.br · 2026-12-16
- [Arrecadação ISSQN](https://dados.pbh.gov.br/api/3/action/datastore_search?resource_id=e2661b68-6363-46fa-9ee5-93a384e9cb40&limit=5) · dados.pbh.gov.br · 2026-12-25
- [Relatório de Tempo Médio de Julgamentos em Primeira Instância – JJT](https://dados.pbh.gov.br/api/3/action/datastore_search?resource_id=81312d5c-1e98-4b65-ae73-50af3548520b&limit=5) · dados.pbh.gov.br · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 10,872.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
