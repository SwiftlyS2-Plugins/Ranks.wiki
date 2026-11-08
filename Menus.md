# Menus

Everything is in one menu: `!rank`. Other commands open a part of it.

---

## Tree

```
Ranks                      !rank
├─ My rank                   rank, points, progress bar
│  └─ Show all ranks         the rank ladder                !ranks
├─ Statistics                                               !stats
│  ├─ Main statistics        your stats ("This season" with seasons on)
│  ├─ All-time statistics    every season added up          (seasons only)
│  ├─ Previous seasons       a finished season              (seasons only)
│  ├─ Weapon stats           Ranks_WeaponStats              !weaponstats
│  │  └─ <weapon>            that weapon's hitbox breakdown
│  ├─ Overall Hit Stats      Ranks_WeaponStats
│  ├─ Combos                 Ranks_CustomCombos             !combos
│  └─ Prestige               Ranks_Prestige                 !prestige
├─ Leaderboard                                              !top
│  ├─ Players                top players by points
│  │  └─ <player>            their statistics
│  └─ Playtime               top players by playtime        !ttop
│     └─ <player>            their statistics
├─ Settings
│  ├─ XP messages            your point messages on/off
│  └─ Reset my rank          with confirmation              !resetmyrank
├─ Help                      lists commands in chat
└─ Admin commands            lists admin commands in chat   (admins only)
```

Module rows appear only when that module is installed. `!top` opens the Players list directly when it's the only leaderboard.

### With seasons on

```
Leaderboard                                                 !top
├─ This season
├─ All time                  every season added up
├─ Previous seasons          a finished season
└─ Playtime                  the same three, by playtime    !ttop
```

Weapon stats and Combos offer the same three choices.

---

## Main statistics

| Row | Shows |
|-----|-------|
| Kills, Deaths, K/D | |
| Assists | |
| Headshots | Count and % of kills |
| Accuracy | Hits, misses and % |
| Rounds, Matches | Won and lost |
| Bombs | Planted and defused |
| Playtime | Time on the server, such as `4d 5h 30m` |

---

## Keys

Defaults: **Shift** up, **F** down, **E** select, **Tab** close.

Change them in SwiftlyS2's `configs/menus/menus.jsonc` (template: `menus.example.jsonc`), not in any Ranks file:

| Block | Applies to |
|-------|------------|
| `"core.menu"` | Every menu |
| A menu id, such as `"ranks.root"` | That menu |

Keys work with the `Buttons` input method. With `Chat`, players type `!1`, `!2`, …

---

## For module authors

Add a row with `RegisterMenuEntry` — see [API Integration](API-Integration#contributing-a-menu-entry).
