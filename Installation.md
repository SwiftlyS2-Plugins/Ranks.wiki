# Installation

## Requirements

- SwiftlyS2
- A connection in SwiftlyS2's `configs/database.jsonc` — MySQL, MariaDB, PostgreSQL or SQLite
- `FollowCS2ServerGuidelines` set to `false` in SwiftlyS2's [core config](https://swiftlys2.net/docs/resources/core-config#global-settings), if you want rank icons on the scoreboard. Set `Scoreboard.RankMode` to `0` instead of leaving the flag on — core re-asserts the icon every tick, so with the flag on each one throws

---

## Steps

1. Drop the plugin folder into `addons/swiftlys2/plugins/`.
2. Make sure `configs/database.jsonc` has the connection you want. Core looks it up by the name in `Database.Connection`, default `default`.
3. Restart the server.
4. Check the console — a successful first boot reports the tables it created and the migrations it ran.

An unknown `Database.Connection` fails startup rather than falling back to the default connection.

---

## First load

Core creates:

| | |
|---|---|
| Config | `config.jsonc`, `points.jsonc`, `ranks.jsonc`, `commands.jsonc` in the plugin's config directory |
| Tables | `ranks_players`, `ranks_players_history`, `ranks_settings`, `ranks_migrations` |
| Translations | `resources/translations/en.jsonc` |

Nothing to import and no SQL to run.

---

## Verifying

| Check | Expectation |
|-------|-------------|
| `!rank` in chat | Your points and rank |
| `!top` | A leaderboard, empty on a fresh install |
| Scoreboard | A rank icon or CS Rating, unless `RankMode` is `Off` |
| `ranks_players` | One row per player who has connected |

---

## Adding modules

Drop a module into the same plugins directory and restart. Install order does not matter. A module installed without core logs a warning and idles.

See [Modules](Modules).
