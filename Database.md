# Database

Ranks and its modules share one connection: `Database.Connection` in [`config.jsonc`](Configuration#database), naming an entry in SwiftlyS2's `configs/database.jsonc`. MySQL, MariaDB, PostgreSQL and SQLite are supported. Tables are created and updated automatically.

---

## Tables

| Table | Holds |
|-------|-------|
| `ranks_players` | Points, stats and playtime |
| `ranks_players_history` | Finished seasons |
| `ranks_settings` | Player settings |
| `ranks_migrations` | Schema version |

| Module | Tables |
|--------|--------|
| `Ranks_WeaponStats` | `ranks_weapon_stats`, `ranks_hit_stats`, `ranks_weapon_hit_stats`, each with a `_period` twin, and `ranks_migrations_weaponstats` |
| `Ranks_EloPoints` | `ranks_elopoints`, `ranks_elopoints_history` |
| `Ranks_CustomCombos` | `ranks_combos`, `ranks_combos_period` |
| `Ranks_Prestige` | None |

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

`ranks_players` becomes `de_ranks_players_s1`. Applies to every table, modules included. Restart to apply.

| Goal | Setup |
|------|-------|
| One ladder across servers | Same prefix and suffix on every server |
| A ladder per server | A different prefix or suffix per server |
| A fresh start every month or N days | [Seasons](#seasons) instead |

---

## Saving

Players are saved every `Database.SaveIntervalSeconds`, at round end, on map change and on disconnect. A crash loses at most one save interval.

---

## Purging

```jsonc
{
  "Ranks": {
    "Database": {
      "PurgeDays": 90
    }
  }
}
```

Deletes players not seen for 90 days, with their past seasons and module data. Runs at server start, and every `Database.MaintenanceIntervalHours` on an empty server when that is set. `PurgeDays: 0` = never.

---

## Seasons

```jsonc
{
  "Ranks": {
    "Database": {
      "VirtualPurgeMode": 1
    }
  }
}
```

| Setting | Seasons |
|---------|---------|
| `VirtualPurgeMode: 1` | Monthly, from 00:00 UTC on the 1st |
| `VirtualPurgeMode: 0` and `VirtualPurgeDays: N` | Every N days, from 00:00 UTC |
| Both `0` *(default)* | Off |

A new season puts everyone back on `Rank.StartPoints` and every stat at zero. Nothing is deleted: past seasons and all-time totals stay in `!top`, `!ttop` and `!stats`. Modules follow automatically.

- Use the same values on every server sharing the database, and change them on all at once.
- Turning seasons on starts the first one immediately. Earlier data shows as **Before seasons**.
- Turning seasons off freezes the current one.
- A new `VirtualPurgeDays` applies from the next season.
- Switching `VirtualPurgeMode` from `0` to `1` resets nobody mid-month: the running season ends on the first 1st after its scheduled end. Keep `VirtualPurgeDays` unchanged until then.
- A season ends at the first round end or save after its boundary.
- `!resetrank` and `!resetmyrank` clear the current season only.

---

## Maintenance

`Database.MaintenanceIntervalHours` repeats the purge, and modules' upkeep, every N hours while no players are online. `0` = only at server start.

---

## Migrations

Ranks migrates its own tables when it starts, and each module's when that module loads — at server start, or later on a running server. On a running server a module's tables are created a moment after it loads, without pausing the game; anything it records before then is logged as an error and saved with its next write. Reloading Ranks within about a second of loading it waits, up to 8 seconds, for that setup to finish.

### Without schema-change rights

On a host that doesn't allow schema changes, run each release's changes by hand before upgrading. Add your prefix and suffix to every table and index name — `awp_` below stands for a prefix.

For 1.3.0, the playtime column. The index is optional; it speeds up the playtime leaderboard on a large table.

```sql
ALTER TABLE ranks_players ADD COLUMN playtime BIGINT NOT NULL DEFAULT 0;
ALTER TABLE ranks_players_history ADD COLUMN playtime BIGINT NOT NULL DEFAULT 0;
CREATE INDEX ix_ranks_players_period_playtime ON ranks_players (period, playtime);
```

Until the column exists, Ranks records nothing.

For 1.2.0:

```sql
-- MySQL and MariaDB only
ALTER TABLE ranks_players MODIFY COLUMN name VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '';
ALTER TABLE ranks_players_history MODIFY COLUMN name VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '';

-- Only with a prefix or suffix: core's ledger, then each module's, such as awp_awp_ranks_migrations_weaponstats
ALTER TABLE awp_awp_ranks_migrations RENAME TO awp_ranks_migrations;
```

For seasons, modules keep per-season tables ending in `_period` or `_history` — create them too. [Ranks_CustomCombos](Module-CustomCombos#seasons) lists its layout.
