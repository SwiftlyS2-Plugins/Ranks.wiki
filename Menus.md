# Menus

Everything a player can do lives in **one menu**, opened with `!rank`. Commands
are shortcuts into its branches, not separate screens.

---

## The tree

```
Ranks                      !rank
├─ My rank                   rank, points, progress bar
│  └─ Show all ranks         the configured ladder          !ranks
├─ Statistics                                               !stats
│  ├─ Main statistics        core's own counters ("This season" when seasons are on)
│  ├─ All-time statistics    every season added up          (seasons only)
│  ├─ Previous seasons       pick a finished season          (seasons only)
│  ├─ Weapon stats           Ranks_WeaponStats              !weaponstats
│  │  └─ <weapon>            that gun's hitbox breakdown
│  ├─ Overall Hit Stats      Ranks_WeaponStats
│  ├─ Combos                 Ranks_CustomCombos             !combos
│  └─ Prestige               Ranks_Prestige                 !prestige
├─ Leaderboard               paged top list                 !top
│  └─ <player>               that player's statistics        (select a row)
├─ Settings
│  ├─ XP messages            on/off toggle
│  └─ Reset my rank          behind a confirmation screen   !resetmyrank
└─ Help                      lists the commands in chat, closes the menu
   Admin commands            lists the admin commands in chat (permission only)
```

Selecting a row under **Weapon stats** opens that weapon's own hitbox breakdown —
the same figures as **Overall Hit Stats**, narrowed to one gun.

Rows under **Statistics** appear only when the module that owns them is
installed. With no modules, Statistics holds Main statistics and a line saying
so.

### With seasons on

When seasons are on ([`Database.VirtualPurgeMode`](Database#seasons) `1`, or
`VirtualPurgeDays` above `0`), **Leaderboard** opens a short screen instead of the
list:

```
Leaderboard                                                 !top
  Season: November 2026      a line under the title, never selected
├─ This season               the current season's top list
├─ All time                  every season added up
└─ Previous seasons          pick a finished season, then its top list
```

The line under the title names a monthly season; any other season shows its last
day instead, such as *Last day: 2026-12-01*.

The same screen appears, with a **Players** row in place of the three seasons,
when a module adds its own board under Leaderboard. Weapon stats and Combos offer
the same this-season, all-time and previous-season choices inside their own
screens. Selecting a player on any board shows their statistics for that board's
season.

---

## Main statistics

| Row | Notes |
|-----|-------|
| Kills, Deaths, K/D | K/D is kills when deaths is zero, not a division error |
| Assists | |
| Headshots | With the percentage of your kills that were headshots |
| Accuracy | Hits and misses, and the percentage |
| Rounds, Matches | Won and lost |
| Bombs | Planted and defused |

**Accuracy is hits ÷ (hits + misses), not hits ÷ shots.** One shotgun blast is a
single trigger pull that can land nine hits, so shots never reconcile; a "miss"
is a trigger pull that damaged nobody.

> Bots are excluded from every counter unless `Rank.BotsEnabled` is on — and
> because the shot that *starts* a miss carries no victim, shots at bots still
> count while the resulting hits do not. Accuracy reads low on a server running
> bots with that setting off. See [Configuration](Configuration).

---

## Settings

Two rows, no command.

- **XP messages** — the per-player override of the server's
  `Points.ShowPointMessages` default. This replaced the old `!togglepointmsg`.
- **Reset my rank** — opens its own confirmation screen rather than resetting on
  the row, because it is the only destructive action in the tree. `!resetmyrank`
  still exists for the server console, where there is no menu. With seasons on it
  resets the current season only.

---

## Navigation

Defaults are **Shift** up, **F** down, **E** select, **Tab** close.

| | |
|---|---|
| Where binds live | `configs/menus/menus.jsonc` — a **SwiftlyS2** file, optional, reloaded live |
| Template | `configs/menus/menus.example.jsonc` |
| Applies to every menu | the `"core.menu"` block inside that file |
| Applies to one menu | a block named after the menu id, e.g. `"ranks.root"` |

> **This is not `core.jsonc`.** The section is *called* `core.menu`, which is the
> usual mix-up — nothing in `core.jsonc`, and nothing in any Ranks config, changes
> menu keys. Ranks sets no keys, renderer or input method in code, so the server
> file always wins.

Binds only apply under the `Buttons` input method. Under `Chat`, players pick
entries by typing `!1`, `!2`, … instead.

Closing a submenu returns to the one that opened it, including a module's screen
returning to **Statistics**.

A player has **one open menu across every plugin**, so opening this closes
another plugin's — that is normal, not a fault.

**Help is the exception: it writes to chat and closes the menu.** A menu row is a
single centred line that clips at roughly 42 characters, which is shorter than
any of the help lines — and chat can be scrolled back to afterwards. It lists
one line per command, using the names from `commands.jsonc`, so a command you
renamed is described under its new name and one you disabled is not listed.

Selecting a row on the **Leaderboard** opens that player's statistics. Offline
players are read from the database, so a listed player always resolves. Only
core's counters are shown there — a module's section is built for whoever is
*looking*, so it cannot render someone else's numbers.

**Admin commands** is the last row and appears only for a player who holds the
permission on at least one of them (`ranks.admin` by default, set per command in
`commands.jsonc`). Each line is filtered the same way, so the list shows exactly
what that player can run — nobody is shown a command that would be refused.

---

## For module authors

A module adds a row with `RegisterMenuEntry`, supplying a section and a factory
that returns the menu to nest. See
[API Integration](API-Integration#contributing-a-menu-entry).
