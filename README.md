# pt-lisboa-events-family

![collection status](badges/project.svg)

**Lisbon family events.** Events in Lisbon that the city's culture agenda marks for children
or families. Part of [Wayfacts](https://github.com/spikinglabs/wayfacts-catalog): open data
that makes life decisions in Europe easier.

- **Decision it helps with:** what to do with children in Lisbon today or this week.
- **Data:** [`exports/records.csv`](exports/records.csv) and
  [`exports/records.jsonl`](exports/records.jsonl), refreshed daily. Fields are described in
  [`schema.yaml`](schema.yaml) and [`dataherb.json`](dataherb.json).
- **Source:** [Agenda Cultural de Lisboa](https://www.agendalx.pt/), published as open data
  by the Câmara Municipal de Lisboa.
- **Licence of the data:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  Credit: "Agenda Cultural de Lisboa, Câmara Municipal de Lisboa (agendalx.pt), CC BY 4.0".
- **Language:** titles and descriptions are in Portuguese, as published.

## How it works

This is a [gleanyard](https://github.com/kausalflow/gleanyard) project. A scheduled GitHub
Actions run reads the source, checks every record against `schema.yaml`, and commits the
export, `status.json` and the DataHerb metadata. No model runs in scheduled collection.

```
schema.yaml            the contract every record meets
research.md            the idea and scope
sources/<id>.yaml      one file per source (delivery + extract + rights)
evidence/              the terms and licence read for each source
exports/               the rights-filtered public export
status.json            health report, written by every scheduled run
```

```bash
pip install gleanyard
gleanyard validate
gleanyard collect
gleanyard export
```

## Naming

Wayfacts repos are named `{country}-{place}-{domain}-{subject}`: ISO 3166 two-letter country
code, the place in its local spelling, one domain from a fixed list (`events`, `places`,
`costs`, `housing`, `mobility`, `childcare`, `health`, `environment`), then the subject. The
same parts are GitHub topics (`country-pt`, `place-lisboa`, `domain-events`).

## Secrets

This repo is public and holds no secrets. Collection needs none. The optional `repair` and
`research` workflows stay off until an API key is added under **Settings → Secrets**; keys
never go into files.
