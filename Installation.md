# Installation

## Requirements

- SwiftlyS2
- A database connection in SwiftlyS2's `configs/database.jsonc` — MySQL, MariaDB, PostgreSQL or SQLite
- For scoreboard rank icons: `FollowCS2ServerGuidelines` set to `false` in SwiftlyS2's [core config](https://swiftlys2.net/docs/resources/core-config#global-settings). Otherwise set `Scoreboard.RankMode` to `0`

---

## Steps

1. Unzip the release into `addons/swiftlys2/plugins/`.
2. Make sure `configs/database.jsonc` has the connection Ranks should use. Ranks uses the one named in `Database.Connection`, default `default`.
3. Restart the server.
4. Check the console: the first start reports the tables it created.

An unknown `Database.Connection` stops Ranks from starting.

---

## Where things are

| What | Path |
|------|------|
| Plugin | `addons/swiftlys2/plugins/Ranks/` |
| Config | `addons/swiftlys2/configs/plugins/Ranks/` — `config.jsonc`, `points.jsonc`, `ranks.jsonc`, `commands.jsonc`, created on first start |
| Translations | `addons/swiftlys2/plugins/Ranks/resources/translations/` |
| Example ladders | `addons/swiftlys2/plugins/Ranks/resources/examples/` |
| Tables | `ranks_players`, `ranks_players_history`, `ranks_settings`, `ranks_migrations`, created on first start |

---

## Verify

| Check | Expect |
|-------|--------|
| `!rank` | Your points and rank |
| `!top` | A leaderboard, empty on a fresh install |
| Scoreboard | A rank icon or CS Rating, unless `RankMode` is `0` |

---

## Modules

Unzip into the same `plugins/` folder and restart. Order doesn't matter. See [Modules](Modules).
