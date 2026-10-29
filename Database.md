# Database

Core and every module share one connection, named by `Database.Connection` in [`config.jsonc`](Configuration#database). It must match an entry in SwiftlyS2's `configs/database.jsonc`; an unknown name fails startup rather than falling back.

MySQL, MariaDB, PostgreSQL and SQLite are supported. Tables are created on first load.

---

## Tables

| Table | Holds |
|-------|-------|
| `ranks_players` | Points, the nine stat counters, first and last seen |
| `ranks_settings` | Per-player preferences, such as the **Settings → XP messages** toggle |
| `ranks_migrations` | Core's schema-version ledger |

Modules own their own tables and get their own ledger, named from the module's plugin id:

| Module | Tables |
|--------|--------|
| `Ranks_WeaponStats` | `ranks_weapon_stats`, `ranks_hit_stats`, `ranks_weapon_hit_stats`, `ranks_migrations_weaponstats` |
| `Ranks_EloPoints` | `ranks_elopoints` |
| `Ranks_CustomCombos` | `ranks_combos` |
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
| Seasons | Bump the suffix; the old tables stay |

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

Deletes players unseen for that many days. `0` disables it. Purged players return as new at `Rank.StartPoints`. Modules receive the purged SteamIDs through `PlayersPurged` and sweep their own tables in the same pass.

---

## Maintenance

```jsonc
{ "Ranks": { "Database": { "MaintenanceIntervalHours": 24 } } }
```

Runs core's maintenance pass on an interval; `0` disables it. Modules hook the same signal through `MaintenanceDue`.

---

## Migrations

Core owns the migration runner. A module registers its assembly through `RegisterMigrations` and core runs it against a ledger derived from the module's id, applying the operator's prefix and suffix. See [API Integration](API-Integration#5-migrations).
