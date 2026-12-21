---
title: Same Game Parlays
excerpt: >-
  Fair prices for same game parlays on a football match, before kick-off and in
  play — the joint chance that every leg wins, its fair odds, and each leg's own
  chance.
deprecated: false
hidden: true
metadata:
  robots: index
---
---
title: Same Game Parlays
description: Fair prices for same game parlays on a football match, before kick-off and in play — the joint chance that every leg wins, its fair odds, and each leg's own chance.
---

# Same Game Parlays (SGP)

`POST /v1/football/sgp`

Fair prices for same game parlays on a football match, before kick-off and in play. You send one
match and any number of combinations of selections (legs). For each combination you get back the
chance that **every** leg wins, its fair decimal odds, each leg's own chance, and the chance you would
get if the legs were independent.

The prices are **fair**: no margin is added. Apply your own.

The price accounts for how the legs are correlated. In the example below, *Home win* and *Over 2.5*
are each likely on their own. Together they are less likely than the two chances multiplied, because
at 1-0 the home side scoring again also takes the match over 2.5, while the away side scoring
threatens the win.

> **Availability:** football only, on request. Access is granted per account (scope `football:sgp:read`).
> Contact us to enable it.

---

## Quick example

```http
POST /v1/football/sgp
Authorization: Bearer sk_...
Content-Type: application/json
```

```json
{
  "fixture_id": 1210807,
  "combos": [
    { "id": "home+over", "legs": [
        { "market_id": 1, "label_id": 1 },
        { "market_id": 4, "label_id": 2, "line": 2.5 } ] },
    { "id": "home+btts", "legs": [
        { "market_id": 1, "label_id": 1 },
        { "market_id": 53, "label_id": 1 } ] }
  ]
}
```

```json
{
  "fixture_id": 1210807,
  "line": "market",
  "priced_at": 1797884530,
  "state": {
    "source": "feed", "half": 2, "minute": 71.54,
    "score": { "home": 2, "away": 0 }, "red_cards": { "home": 0, "away": 0 },
    "live_stats": true
  },
  "combos": [
    { "id": "home+over", "probability": 0.537408, "fair_odds": 1.861, "independent_probability": 0.552938,
      "legs": [
        { "market_id": 1, "label_id": 1, "handicap": null, "line": null, "probability": 0.963558 },
        { "market_id": 4, "label_id": 2, "handicap": null, "line": 2.5, "probability": 0.57385 } ] },
    { "id": "home+btts", "probability": 0.286512, "fair_odds": 3.49, "independent_probability": 0.311804,
      "legs": [
        { "market_id": 1, "label_id": 1, "handicap": null, "line": null, "probability": 0.963558 },
        { "market_id": 53, "label_id": 1, "handicap": null, "line": null, "probability": 0.323592 } ] }
  ]
}
```

---

## Request

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `fixture_id` | integer | yes | Our fixture ID (as in `/football/fixtures` and `/football/livescores`). |
| `combos` | array | yes* | 1 to 500 combinations, see below. |
| `legs` | array | yes* | Shortcut for a single combination: `"legs": [...]` is the same as `"combos": [{ "legs": [...] }]`. |
| `line` | string | no | Which pre-match starting point to price from: `market` (default) or `own`. See [Pricing lines](#pricing-lines). |
| `state` | object | no | The match state to price at, from your own feed. Without it we use ours. See [Sending your own match state](#sending-your-own-match-state). |

\* Send `combos` or `legs`.

### A combination

| Field | Type | Description |
|-------|------|-------------|
| `id` | string or number | Optional. Your own reference, returned as it is. Default: the combination's position (`"0"`, `"1"`, ...). |
| `legs` | array | 1 to 12 legs. |

### A leg

Legs use our own selection IDs, the same as in odds and prediction-market odds
([market and label IDs](../docs/markets.md)):

| Field | Type | Description |
|-------|------|-------------|
| `market_id` | integer | The market. |
| `label_id` | integer | The outcome within the market. |
| `handicap` | number | Asian handicap: **the selection's own** handicap (Away +1.5 = `1.5`). Totals: the total. |
| `line` | number | Asian handicap: **the home team's** handicap, for both labels (Away +1.5 = `-1.5`). Totals: the total. |

For an Asian handicap send `handicap`, `line` or both. If you send both, they must agree. For a total,
`line` or `handicap` is enough.

---

## Supported markets

Every leg is settled on the score at the end of **regular time** (90 minutes plus stoppage time).

| `market_id` | Market | `label_id` | Lines |
|---|---|---|---|
| 1 | 3Way Result | 1 Home, 0 Draw, 2 Away | - |
| 2 | Asian Handicap | 1 Home, 2 Away | half lines only (-1.5, 0.5, ...) |
| 3 | Goal Line | 1 Under, 2 Over | half lines only |
| 4 | Match Goals | 1 Under, 2 Over | half lines only |
| 7 | Correct Score | `1` + home goals + away goals (121 = 2:1) | - |
| 52 | Odd/Even (total goals) | 1 Odd, 2 Even | - |
| 53 | Both Teams To Score | 1 Yes, 2 No | - |
| 57 | Team Total Goals | 11 Home Under, 12 Home Over, 21 Away Under, 22 Away Over | half lines only |
| 58 | Double Chance | 10 Home or Draw, 2 Draw or Away, 12 Home or Away | - |
| 59 | Clean Sheet | 11 Home Yes, 12 Home No, 21 Away Yes, 22 Away No | - |

Whole and quarter lines (2.0, 2.25, ...) can be refunded in full or in part, and venues settle such a
leg inside a parlay in different ways. So they are refused with `unsupported_line`.

Any other market is refused with `unsupported_market`. That includes 1st-half markets, corners, cards
and player markets.

A leg that is already decided counts as decided. For example, at 2-0 *Over 1.5* has probability 1 and
*Draw* has probability close to 0.

---

## Response

| Field | Type | Description |
|-------|------|-------------|
| `fixture_id` | integer | As sent. |
| `line` | string | The pricing line used. |
| `priced_at` | integer | Unix time (seconds). |
| `state` | object | The match state the prices are for. See below. |
| `combos` | array | One entry per combination, in the order sent. |

### `state`

| Field | Description |
|-------|-------------|
| `source` | `client` = the state you sent, `feed` = our live feed, `prematch` = before kick-off. |
| `half`, `minute` | The clock priced at. See [Clock](#clock). |
| `score` | Goals so far `{ home, away }`. |
| `red_cards` | Sending-offs so far `{ home, away }`. |
| `live_stats` | `true` when live statistics were used (see [Statistics](#statistics)). |

**Check `state` on every answer.** It tells you what the price assumes. If it is behind your own feed,
for example missing a goal you have already seen, send your own `state`.

### A priced combination

| Field | Type | Description |
|-------|------|-------------|
| `id` | string or number | Your reference. |
| `probability` | number | The fair chance that every leg wins (0-1, six decimals). |
| `fair_odds` | number or null | `1 / probability`, decimal. `null` when the probability is below 0.0001. |
| `independent_probability` | number | The legs' chances multiplied, as if they were independent. Compare it with `probability` to see the correlation. |
| `legs` | array | The legs as sent, each with its own `probability`. |

### A refused combination

One bad combination does not fail the request. It comes back with an `error` instead of a price:

```json
{ "id": "c7", "error": { "code": "unsupported_line", "leg": 1, "message": "market 4: only half lines (x.5), got 2.0" } }
```

`leg` is the position of the leg at fault, counted from 0.

| `code` | Meaning |
|---|---|
| `unsupported_market` | The market is not priced in an SGP. |
| `unsupported_line` | A whole or quarter line. |
| `unknown_label` | The market has no such `label_id`. |
| `missing_line` | A handicap or total leg without its line. |
| `inconsistent_line` | Asian handicap: `handicap` and `line` disagree. |

Contradictory legs, such as *Home* and *Away*, are not an error: the combination gets `probability` 0.

---

## Pricing lines

Every price starts from a pre-match view of the match, which the live state then moves:

| `line` | Pre-match starting point |
|---|---|
| `market` (default) | The bookmakers' pre-match result and goal-line prices: the latest before kick-off, the closing prices once the match is under way. |
| `own` | Our own pre-match expected goals per team ([Team Expected Metrics](../docs/team-expected-metrics-v2)), without any bookmaker price. |

Before kick-off the `market` line reproduces the pre-match result and goal-line prices exactly, with the
bookmaker margin removed. Correlations between the legs come from the model.

In play, neither line uses live odds: only the pre-match starting point and the match state.

A match without the needed pre-match data is refused with `no_anchor`. Lower leagues are more often
without our own expected goals than without market prices.

---

## Match state

### Our state

Without `state` we price:

- **before kick-off:** at minute 0;
- **in play:** at the state from our live feed (clock, goals, red cards and the match statistics), at the
  moment of the request.

At half-time a match is priced for the start of the 2nd half.

If our feed cannot give a reliable state at that moment, for example while a goal is still being
confirmed, the request is refused with `state_unavailable`. Send your own `state`.

### Sending your own match state

If your feed is faster than ours, send the state yourself. It **replaces ours as a whole**: nothing
from our feed is mixed in. The pre-match starting point (see [Pricing lines](#pricing-lines)) is
still ours.

```json
{
  "fixture_id": 1210807,
  "state": {
    "half": 2,
    "minute": 71,
    "second": 32,
    "first_half_length": 46.2,
    "goals": [
      { "team": "home", "half": 1, "minute": 23 },
      { "team": "home", "half": 2, "minute": 58.5 }
    ],
    "red_cards": [],
    "stats": {
      "shots_on_target": { "home": 6, "away": 2 },
      "shots": { "home": 14, "away": 7 },
      "dangerous_attacks": { "home": 61, "away": 38 },
      "corners": { "home": 5, "away": 3 }
    },
    "stats_10": {
      "shots_on_target": { "home": 5, "away": 2 },
      "shots": { "home": 12, "away": 6 },
      "dangerous_attacks": { "home": 52, "away": 33 },
      "corners": { "home": 4, "away": 3 }
    }
  },
  "combos": [ ... ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `half` | 1 or 2 | yes | The half being played. At half-time send `2` and minute `45`. |
| `minute` | number | yes | The match clock (see [Clock](#clock)). Decimals allowed (71.5 = 71:30). |
| `second` | number | no | 0-59, added to `minute`. |
| `first_half_length` | number | no | 2nd half only: how many minutes the 1st half lasted, stoppage included (e.g. 47.5). Default: a typical length. |
| `goals` | array | no | Every goal so far: `{ team: "home" \| "away", half, minute }`. Own goals count for the team credited. |
| `red_cards` | array | no | Every sending-off so far (a second yellow included), same format. |
| `stats` | object | no | The match statistics now (see [Statistics](#statistics)). |
| `stats_10` | object | no | The same statistics as they stood **10 minutes of play** earlier. |

The score is the number of goals listed per team. An event timed after the current clock is refused
(`bad_state`).

Send the time of each goal and red card as exactly as you have it. The model uses when they happened
as well as how many there are, but small timing errors move the price very little.

#### Clock

The clock runs as on a match clock:

- **1st half:** minutes since kick-off. Stoppage time continues the count: 45+2 is `47`.
- **2nd half:** starts at `45`. 60 minutes into the match is `60`, and 90+3 is `93`.

#### Statistics

The statistics `shots_on_target`, `shots`, `dangerous_attacks` and `corners`, each as
`{ home, away }` match totals, sharpen the in-play price. They are used only when **all four** are in
both `stats` and `stats_10`. Otherwise the price uses the score, cards and clock alone, and
`state.live_stats` is `false`.

---

## Speed

- Send all the combinations you need for one match state in **one request**: the state is evaluated
  once, then each combination costs microseconds.
- A request repeating a state that was priced recently is answered from cache. This is the case for
  the same match and the same clock, events and statistics.
- When the state changes (the clock moves, a goal is scored), the first request is a few milliseconds
  slower.

---

## Errors

Request errors use the HTTP status and an `error` object:

```json
{ "error": { "code": "state_unavailable", "message": "our live state of this match is not available right now: send state" } }
```

| Status | `code` | Meaning |
|---|---|---|
| 400 | `bad_request` | The body is malformed: fixture_id, line, combos or a leg. |
| 400 | `bad_state` | Your `state` is invalid. The message says which field. |
| 403 | - | The account has no access to SGP. |
| 404 | `fixture_not_found` | Unknown `fixture_id`. |
| 409 | `match_closed` | Regular time is over, or the match will not be played (finished, extra time, postponed, cancelled ...). |
| 409 | `no_anchor` | The match lacks the pre-match data for the requested `line`. |
| 409 | `state_unavailable` | No reliable live state from our feed right now. Send `state`. |
| 503 | `pricing_unavailable` | Temporary. Retry. |
