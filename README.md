# iLuvRetroAchievements curated content

Public lists read by the iLuvRetroAchievements Android app. The app downloads them from
`https://raw.githubusercontent.com/luvwrld999/iLuvRetroAchievements-content/main/` and falls back to a
copy bundled in the APK when it's offline or a file can't be read.

- `events.json`: Games of the Month and community events (the app refreshes it every 12 hours)
- `hubs.json`: franchise and genre hubs (the app refreshes it every 24 hours)

Both files are a JSON array of objects. A malformed file is ignored as a whole, so check it with
`python3 -m json.tool events.json` before pushing. Unknown fields are ignored.

All IDs are real RetroAchievements IDs: a game ID is the number in `retroachievements.org/game/{id}`,
a hub ID the number in `retroachievements.org/hub/{id}`.

## events.json

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | no | Stable key. Defaults to `month_key\|event_type\|title`. |
| `month_key` | string | yes | e.g. `2026-12` |
| `title` | string | yes | |
| `event_type` | string | yes | `GAMES_OF_THE_MONTH` fills the Events carousel; anything else shows as a community event card. |
| `description` | string | no | |
| `ra_game_ids` | int[] | yes | RA game IDs |
| `banner_tag` | string | no | |
| `ends_at` | string | yes | ISO-8601 with offset, e.g. `2026-12-31T23:59:59Z`. Drives the countdown. |
| `is_active` | bool | no | Default `true`. The app skips `false` entries. |

```json
[
  {
    "month_key": "2026-12",
    "title": "Games of the Month: December 2026",
    "event_type": "GAMES_OF_THE_MONTH",
    "ra_game_ids": [1234, 5678],
    "ends_at": "2026-12-31T23:59:59Z"
  }
]
```

## hubs.json

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | no | Not used by the app; free for your own notes. |
| `ra_hub_id` | int | yes | RA hub ID |
| `title` | string | yes | |
| `category` | string | yes | `HACK_HUB`, `FRANCHISE` or `GENRE`. Other values are skipped. |
| `description` | string | no | |
| `featured_game_ids` | int[] | no | RA game IDs shown in the hub |
| `sort_order` | int | no | Default `100`; lower comes first. |
| `is_pinned` | bool | no | Default `false`; pinned hubs come before the rest. |

```json
[
  {
    "ra_hub_id": 1234,
    "title": "Example Franchise",
    "category": "FRANCHISE",
    "featured_game_ids": [1234],
    "sort_order": 10
  }
]
```

The examples use placeholder IDs; replace them with real ones.

## Keeping the app's bundled copy current

The app repo keeps a copy of both files in `core/network/src/main/assets/curated/`. Copy them over
before each app release so offline users see recent lists.
