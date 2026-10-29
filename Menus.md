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
│  ├─ Main statistics        core's own counters
│  ├─ Weapon stats           Ranks_WeaponStats              !weaponstats
│  ├─ Hit stats              Ranks_WeaponStats
│  ├─ Combos                 Ranks_CustomCombos             !combos
│  └─ Prestige               Ranks_Prestige                 !prestige
├─ Leaderboard               paged top list                 !top
├─ Settings
│  ├─ XP messages            on/off toggle
│  └─ Reset my rank          behind a confirmation screen   !resetmyrank
└─ Help                      how points and ranks work
```

Rows under **Statistics** appear only when the module that owns them is
installed. With no modules, Statistics holds Main statistics and a line saying
so.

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
  still exists for the server console, where there is no menu.

---

## Navigation

The framework owns the keys. Closing a submenu returns to the one that opened
it, including a module's screen returning to **Statistics**.

A player has **one open menu across every plugin**, so opening this closes
another plugin's — that is normal, not a fault.

---

## For module authors

A module adds a row with `RegisterMenuEntry`, supplying a section and a factory
that returns the menu to nest. See
[API Integration](API-Integration#contributing-a-menu-entry).
