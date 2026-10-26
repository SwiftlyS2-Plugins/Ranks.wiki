# Database

Core and every module share **one** connection, so an operator configures credentials once.

---

## Choosing the connection

```jsonc
{
  "Ranks": {
    "Database": {
      "Connection": "default"
    }
  }
}
```

`Connection` names an entry in SwiftlyS2's `configs/database.jsonc`. MySQL, MariaDB, PostgreSQL and
SQLite are all supported; core generates the right SQL per driver.

> [!WARNING]
> **An unknown connection name is a hard failure, deliberately.** SwiftlyS2 would silently fall back
> to the default connection, which means a typo quietly writes every rank to the wrong database.
> Core opens the named connection at boot and refuses to start instead.

---

## Tables

Core creates these on first load. There is nothing to import by hand.

| Table | Holds |
|-------|-------|
| `ranks_players` | One row per player: points, the nine stat counters, first and last seen |
| `ranks_settings` | Per-player preferences, such as the `!togglepointmsg` state |
| `ranks_migrations` | Core's schema-version ledger |

Modules own their own tables and get their **own** ledger, derived from the module's plugin id —
for example `ranks_migrations_weaponstats`. A module never writes to core's tables.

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

Both are applied to every table name, core's and every module's — `ranks_players` becomes
`de_ranks_players_s1`.

### Why they exist

One database, several servers, and a choice:

| Goal | Setup |
|------|-------|
| **Shared ladder** — one rank follows a player across all servers | Same prefix/suffix everywhere (or none) |
| **Separate ladders** — each server has its own | A distinct prefix or suffix per server |
| **Seasons** | Bump the suffix (`_s1` → `_s2`); the old tables stay for history |

> [!WARNING]
> **Both are restart-only, unlike every other setting.** Changing one points the server at a
> different table set and migrates nothing, so the change cannot be applied safely mid-session.
> Saving `config.jsonc` appears to do nothing until the server restarts.

> [!NOTE]
> **A module cannot opt out.** Core resolves every table name through the same prefix/suffix, which
> is exactly what stops a module writing an unprefixed table onto a prefixed server. Modules ask
> core for their table names rather than building them.

---

## Persistence

Records are **resident in memory** while a player is connected, and written:

- every `Database.SaveIntervalSeconds` (default `300`),
- on disconnect,
- on map change,
- at round end.

The in-memory record is authoritative, so core writes **absolute values** rather than deltas. A
crash costs at most one save interval rather than corrupting a total.

### Tuning the interval

| Value | Trade-off |
|-------|-----------|
| Lower (60) | Less lost on a crash; more writes |
| Default (300) | Fine for almost everyone |
| Higher (900) | Fewer writes; a crash costs up to 15 minutes of play |

A disconnect always flushes, so the interval only governs what an *unclean shutdown* costs.

---

## Purging inactive players

```jsonc
{
  "Ranks": {
    "Database": {
      "PurgeDays": 90
    }
  }
}
```

Deletes players unseen for that many days. `0` — the default — disables it entirely.

Purging keeps `!top` meaningful on a long-running server and keeps the table small. Modules are
told which players were purged (`PlayersPurged`) so they can sweep their own tables in the same
pass, rather than accumulating orphan rows.

> [!WARNING]
> **Purging is permanent.** A purged player returns as a brand-new one at `Rank.StartPoints`. Think
> about whether your community expects that before enabling it.

---

## Scheduled maintenance

```jsonc
{
  "Ranks": {
    "Database": {
      "MaintenanceIntervalHours": 24
    }
  }
}
```

Runs core's maintenance pass on an interval; `0` disables it. Modules can hook the same signal
(`MaintenanceDue`) so heavy work across the whole install happens in **one** quiet window rather
than each module picking its own.

---

## Migrations

Core owns the migration runner. A module registers its migration assembly with core and core runs
it, against a ledger core derives from the module's id.

That is not bureaucracy — it is what applies your prefix and suffix. A module running its own
runner would write `weapon_stats` on a server where every other table is `de_weapon_stats_s1`.

Module authors: see [API Integration](API-Integration#5-migrations).

---

## Backing up

Nothing in Ranks backs itself up. Use your database's own tooling.

The tables worth keeping are `ranks_players` (the ladder itself) and any module tables. Config
files live on disk with the plugin and are not in the database.

---

## Next steps

- [Configuration](Configuration#database) — the settings table
- [API Integration](API-Integration) — how a module gets its own tables
- [Troubleshooting](Troubleshooting) — connection and table problems
