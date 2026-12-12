---
title: DEV Environment
excerpt: >-
  The first_dev integration for your DEV back office — a separate key, its own
  brand configurations, DEV event and league ids, and content priced from your
  DEV odds.
deprecated: false
hidden: true
metadata:
  robots: index
---
---
title: DEV Environment
description: The first_dev integration for your DEV back office — a separate key, its own brand configurations, DEV event and league ids, and content priced from your DEV odds.
---

# DEV environment (`first_dev`)

Your DEV environment has its own integration in our API: **`first_dev`**. It is built on your DEV
feed, so every external id it reads and returns is a DEV id. It is kept fully apart from your
production integration, `first`.

Use `first_dev` from your DEV back office and DEV servers. Use `first` from production only.

---

## What is the same

- **Host and paths.** The base URL is the same as production: `https://api.sstrader.com/v1`.
  Every endpoint, request and response in [Brand configuration](brand-configuration.md) works the
  same way. Only the integration name and the key change.
- **Catalog.** Markets, selections and leg limits are the same as in production.
- **Team ids.** DEV uses the same team ids as production, so `ext_team_ids`, `ext_home_ids` and
  `ext_away_ids` take the ids you already know.

## What is different

| | Production | DEV |
|---|---|---|
| Integration name | `first` | `first_dev` |
| API key | your production key | a separate DEV key, which we send you |
| Brand configurations | saved under `first` | saved under `first_dev`, independent |
| Event, league, master league and country ids | production ids | DEV ids |
| Prices that content is generated from | your production odds | your DEV odds |

### A separate key

The DEV key is entitled to `first_dev` only, and the production key to `first` only. Calling the
other environment's integration returns `403`:

```
GET /v1/integrations/first/football/catalog          with the DEV key   ->  403
GET /v1/integrations/first_dev/football/catalog      with the DEV key   ->  200
```

Keep the DEV key out of production configuration. Content read with it is DEV content.

### Separate brand configurations

Brand configurations are saved per integration. Nothing saved under `first` appears under
`first_dev`, and saving a DEV brand never changes a production brand, even when the
`domain_id` / `agent_id` pair is the same. Start DEV with no brands configured and save the ones
you test:

```
GET  /v1/integrations/first_dev/football/catalog
PUT  /v1/integrations/first_dev/brands/{domain_id}/{agent_id}/football/insights
GET  /v1/integrations/first_dev/brands?page=1&per_page=100
```

The rules are the production rules: a brand with no saved configuration gets an empty list.

### DEV ids

Your DEV feed has its own event, league, master league and country ids, and no event id is the same
in both environments. In DEV:

- `include=integration` returns the DEV event payload (`"provider": "first_dev"`, DEV
  `ext_event_id`, DEV league ids).
- `filter[integration]` takes DEV ids: `ext_event_ids`, `ext_league_ids`,
  `ext_master_league_ids`, `ext_country_ids`. A production id finds nothing there.
- `mapped_only` keeps only the events your DEV feed carries.

You can name the integration in `providers:`. The DEV key is entitled to `first_dev` only, so leaving
it out gives the same result. Naming it makes logs easier to read:

```
GET /v1/football/insights?filter[integration]=providers:first_dev;domain_id:12;agent_id:345&include=integration
```

### Content and prices

Insights and bet builders for DEV are generated from your DEV odds. `price.min` / `price.max` and
`total_price` in a DEV brand configuration are therefore compared with DEV prices, and each item's
odd is a DEV selection.

DEV content is test content:

- There is less of it than in production. It covers only the events your DEV feed carries.
- Event dates and league names follow your DEV feed, so they can differ from production for the
  same match.
- Volume and markets can change while we test. Do not compare DEV numbers with production.

Football only, as in production.

---

## Checklist

1. Store the DEV key in your DEV environment only.
2. Point your DEV back office at `/v1/integrations/first_dev/...`.
3. Save the brands you want to test (`PUT .../first_dev/brands/{domain_id}/{agent_id}/football/{product}`).
4. Read content with the DEV key and `filter[integration]=domain_id:..;agent_id:..`, using DEV ids
   in any other `filter[integration]` key.

Questions or a key that returns `403` on `first_dev`: contact us. The key may still need to be
enabled for brand configuration.