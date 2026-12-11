---
title: Participants
excerpt: Details about a specific team or competitor involved in the match.
deprecated: false
hidden: false
metadata:
  robots: index
---
---
title: Participants
description: The two teams of a fixture - id, name, league position, home/away role and the team's usual kit colors.
---

# Participants

`participants` is part of every fixture object. It is **included automatically** - there is no
`include=participants` to add and nothing to filter. It is returned by `GET /football/fixtures`,
`GET /football/livescores`, `GET /football/fixtures/search` and every other endpoint that returns
fixture objects (insights, bet builders, odds alerts, last fixtures...). Basketball fixtures carry the
same array.

Each fixture has exactly two entries, one per team: `location: "home"` and `location: "away"`. Match
`team_id` in other includes (statistics, lineups, metrics...) against `participants[].id` to tell the
sides apart.

## 📄 Example JSON

```json
{
  "participants": [
    {
      "id": 19,
      "name": "Arsenal",
      "position": 1,
      "location": "home",
      "kit": {
        "kit": "#F0F0F0,#C40010,#C40010,#C40010,#999999,#888888,#F0F0F0,#F0F0F0,#F0F0F0,#C40010,#F0F0F0",
        "participant": "#C40010",
        "alt_kit": "#F4F48A,#F4F48A,#F0F0F0,#F0F0F0,#F0F0F0,#0046A8,#0A0A0A,#F4F48A,#0A0A0A,#0A0A0A,#0A0A0A",
        "alt_participant": "#F4F48A",
        "pattern": null
      }
    },
    {
      "id": 8,
      "name": "Liverpool",
      "position": 3,
      "location": "away",
      "kit": null
    }
  ]
}
```

***

## Field Descriptions

| Field    | Type           | Description |
| -------- | -------------- | ----------- |
| id       | integer        | Unique identifier of the team. |
| name     | string         | Localized name of the team (follows `language`). |
| position | integer        | The team's current standing/rank in its league table, `null` when unknown. |
| location | string         | `home` for the hosting team, `away` for the visiting team. |
| kit      | object \| null | The team's usual kit colors, known before the match. `null` when we hold no colors for the team. See below. |

### `kit`

| Field           | Type           | Description |
| --------------- | -------------- | ----------- |
| kit             | string         | Comma-separated hex colors of the team's main (home) kit. |
| participant     | string \| null | The main kit's representative color - for badges, charts and UI accents. |
| alt_kit         | string \| null | The team's most worn other kit, for when the two teams' main colors clash. `null` when only one kit is known. |
| alt_participant | string \| null | The other kit's representative color. |
| pattern         | string \| null | Shirt pattern when known: `plain`, `stripes`, `hoops`, `halves`, `sash`, `band`, `quarters`. Usually `null`. |

The colors use the same format as `PARTICIPANT_COLORS` in [`include=metadata`](metadata.md), so one
piece of client code can draw both.

***

## Team colors vs. match colors

- `participants[].kit` is the team's **usual** colors, taken from its recent matches. It is there days
  before kick-off and is the same in every fixture of that team.
- `PARTICIPANT_COLORS` in `include=metadata` is the kit **worn in that match** (home, away or third). The
  provider sends it only around kick-off, usually together with the lineups.

Recommended order for showing a team's colors:

1. the fixture's own `PARTICIPANT_COLORS` from `include=metadata`, when present;
2. else `participants[].kit` - for the away team, `alt_kit` when its `kit` is too close to the home
   team's;
3. else a neutral default.

Basketball: `kit` is always `null` for now.

<br />
