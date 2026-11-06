# Database

Core and every module share one connection, named by `Database.Connection` in [`config.jsonc`](Configuration#database). It must match an entry in SwiftlyS2's `configs/database.jsonc`; an unknown name fails startup rather than falling back.

MySQL, MariaDB, PostgreSQL and SQLite are supported. Tables are created on first load.

---

## Tables

| Table | Holds |
|-------|-------|
| `ranks_players` | Points, the nine stat counters, first and last seen, and the season (`period`) they belong to |
| `ranks_players_history` | Each finished season's final figures, one row per player and season |
| `ranks_settings` | Per-player preferences, such as the **Settings → XP messages** toggle |
| `ranks_migrations` | Core's schema-version ledger |

Modules own their own tables and get their own ledger, named from the module's plugin id:

| Module | Tables |
|--------|--------|
| `Ranks_WeaponStats` | `ranks_weapon_stats`, `ranks_hit_stats`, `ranks_weapon_hit_stats` (all time), their `_period` twins (per season), `ranks_migrations_weaponstats` |
| `Ranks_EloPoints` | `ranks_elopoints` (current season), `ranks_elopoints_history` (finished seasons) |
| `Ranks_CustomCombos` | `ranks_combos` (all time), `ranks_combos_period` (per season) |
| `Ranks_Prestige` | none |

---

## Prefixes and suffixes

```jsonc
{
  "Ranks": {
    "Database": {
      "TablePrefix": "de_",
      "TableSuffix": "_s1"
    }
  }
}
```

Applied to every table name, core's and every module's — `ranks_players` becomes `de_ranks_players_s1`. Both are restart-only.

| Goal | Setup |
|------|-------|
| Shared rank ladder across servers | Same prefix and suffix everywhere, or none |
| Separate rank ladder per server | A distinct prefix or suffix per server |
| Seasons | [`VirtualPurgeDays`](#seasons) — no new tables, and past seasons stay visible in game |

Modules resolve their table names through core, so a module cannot opt out.

---

## Persistence

Records stay in memory while a player is connected and are written:

- every `Database.SaveIntervalSeconds` (default `300`)
- on disconnect
- on map change
- at round end

Writes are absolute, not deltas. An unclean shutdown costs at most one save interval; a disconnect always flushes.

---

## Purging

```jsonc
{ "Ranks": { "Database": { "PurgeDays": 90 } } }
```

Deletes players unseen for that many days. `0` disables it. Purged players return as new at `Rank.StartPoints`. Their past seasons are deleted with them. Modules receive the purged SteamIDs through `PlayersPurged` and sweep their own tables in the same pass.

---

## Seasons

```jsonc
{ "Ranks": { "Database": { "VirtualPurgeDays": 30 } } }
```

Every 30 days a new season starts: everyone's points restart at `Rank.StartPoints` and every statistic at zero. Nothing is deleted — a "virtual" purge. The season that ended is kept, and players are told in chat when a new one begins.

| Where | Shows |
|-------|-------|
| `!top` → **This season** | The current season's leaderboard |
| `!top` → **All time** | Every season added up, ranked as if nobody had ever been reset |
| `!top` → **Previous seasons** | Any finished season's final leaderboard |
| `!stats` | The same three views of your own statistics |

Modules follow core's seasons with no settings of their own: weapon stats and combo counts get the same three views, Elo ratings restart each season, and prestige levels restart with the points they come from.

- **Season boundaries are fixed, not counted from when you switched it on.** Seasons are blocks of N days on a UTC calendar starting Monday 5 January 1970, so `7` always starts on Monday at 00:00 UTC. A season ends at the first round end — or the first save, at most `SaveIntervalSeconds` later — after its boundary.
- **Switching it on starts the first season immediately.** Everything recorded before then appears as **Before seasons**.
- **Switching it off freezes the current season** instead of starting a new one. A changed number takes effect at its next season boundary, so the current season may run a little shorter or longer once.
- **Use the same value on every server sharing the database.** Each server works out the boundaries on its own.
- **`!resetrank` and `!resetmyrank` reset the current season only.** Finished seasons keep the player's results.

Each finished season moves to `ranks_players_history`, and modules keep their per-season figures in tables ending in `_period` or `_history`. On a host that does not allow schema changes, create these by hand before upgrading.

---

## Maintenance

```jsonc
{ "Ranks": { "Database": { "MaintenanceIntervalHours": 24 } } }
```

Runs core's maintenance pass on an interval; `0` disables it. Modules hook the same signal through `MaintenanceDue`.

---

## Migrations

Core owns the migration runner. A module registers its assembly through `RegisterMigrations` and core runs it against a ledger derived from the module's id, applying the operator's prefix and suffix. See [API Integration](API-Integration#5-migrations).
