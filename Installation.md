# Installation

Core creates everything it needs on first load. There is nothing to import by hand and no SQL to run.

---

## Requirements

- **SwiftlyS2**
- **A database connection** in SwiftlyS2's `configs/database.jsonc` — MySQL, MariaDB, PostgreSQL or SQLite
- **`FollowCS2ServerGuidelines` set to `false`** in SwiftlyS2's
  [core config](https://swiftlys2.net/docs/resources/core-config#global-settings) — only if you want
  rank icons on the scoreboard

Core and every module share that one connection, so an operator configures credentials once.

> [!CAUTION]
> **`FollowCS2ServerGuidelines` defaults to `true`, and the scoreboard rank fields are protected
> schema fields.** With the flag on, writing them throws; core catches it and logs a warning, so
> rank icons silently never appear while everything else works. Points, ranks, stats, commands and
> clan tags are all unaffected — this only gates the icons. See
> [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons#how-it-works).

---

## Steps

1. **Drop the plugin folder** into `addons/swiftlys2/plugins/`.

2. **Make sure `configs/database.jsonc` has the connection you want.** Core looks up the entry by
   the name in `Database.Connection`, which defaults to `default`.

3. **Restart the server.** Core creates its tables, runs any module migrations, and writes its four
   config files.

4. **Check the console.** A successful first boot reports the tables it created and the migrations
   it ran.

> [!NOTE]
> **An unknown `Database.Connection` is a hard failure, deliberately.** SwiftlyS2 would silently
> fall back to the default connection, which means a typo quietly writes every rank to the wrong
> database. Core opens the named connection at boot and refuses to start instead.

---

## What appears on first load

Four files in the plugin's config directory, all reloaded on save — edit one and the change applies
without a restart.

| File | Holds | Page |
|------|-------|------|
| `config.jsonc` | Database, gates, scoreboard, multipliers, general behaviour | [Configuration](Configuration) |
| `points.jsonc` | What each event is worth | [Points and Events](Points-And-Events) |
| `ranks.jsonc` | The rank tiers | [Rank Ladder](Rank-Ladder) |
| `commands.jsonc` | Command names, aliases and permissions | [Commands](Commands) |

And two tables on the configured connection:

| Table | Holds |
|-------|-------|
| `ranks_players` | One row per player: points, the nine stat counters, first and last seen |
| `ranks_settings` | Per-player preferences, such as the `!togglepointmsg` state |

Plus `ranks_migrations`, the schema-version ledger. See [Database](Database) for prefixes, suffixes
and sharing one database between several servers.

---

## Picking a database

| Driver | Good for |
|--------|----------|
| **MySQL / MariaDB** | Several servers sharing one ladder; the usual choice |
| **PostgreSQL** | Same, if that is what you already run |
| **SQLite** | A single server, or a test box — no server process to manage |

All three are supported equally; core generates the right SQL per driver. The only thing that
changes between them is the connection entry.

---

## Verifying it works

1. Join the server and type `!rank`. A fresh player starts at `Rank.StartPoints` (default `0`).
2. Get a kill. You should see a point message in chat, unless `Points.ShowPointMessages` is off.
3. Type `!top`. You should appear on the leaderboard.

If points are not moving, the usual cause is a gate rather than a bug — see
[Troubleshooting](Troubleshooting).

> [!WARNING]
> **`Rank.MinPlayers` defaults to `4`.** On an empty test server nothing is awarded, and that looks
> exactly like a broken install. Lower it, or bring enough humans.

---

## Adding modules

Modules are separate plugins that attach to core through its shared interface. Drop one into the
same plugins directory and restart — core will run its migrations and the module will find core on
its own.

A module installed **without** core does not fail the server: it reports that it is idle and does
nothing. See [Modules](Modules).

---

## Next steps

- [Configuration](Configuration) — every setting explained
- [Points and Events](Points-And-Events) — decide what each action is worth
- [Rank Ladder](Rank-Ladder) — match the tiers to your server's pace
- [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons) — pick how ranks are drawn in-game
