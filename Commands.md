# Commands

Names, aliases and permissions live in `commands.jsonc`. An empty `Command` removes the command. Name changes are restart-only.

---

## Player commands

| Command | Aliases | Description |
|---------|---------|-------------|
| `!rank` | `!myrank` | Your points, rank and position |
| `!ranks` | `!ranklist` | The configured rank ladder |
| `!top` | `!ranktop` | Leaderboard |
| `!stats` | `!mystats` | Your kills, deaths, assists and objectives |
| `!settings` | `!options` | Your preferences |
| `!resetmyrank` | — | Reset your own points |
| `!togglepointmsg` | — | Toggle point messages for yourself |

## Admin commands

All require the `ranks.admin` permission.

| Command | Description |
|---------|-------------|
| `!setpoints` | Set a player's points to an absolute value |
| `!givepoints` | Add points to a player |
| `!removepoints` | Subtract points from a player |
| `!resetrank` | Reset a player's points |

---

## Default file

```jsonc
{
  "Commands": {
    "All": {
      "rank":            { "Command": "rank",            "Aliases": [ "myrank" ],   "Permission": "" },
      "ranks":           { "Command": "ranks",           "Aliases": [ "ranklist" ], "Permission": "" },
      "top":             { "Command": "top",             "Aliases": [ "ranktop" ],  "Permission": "" },
      "stats":           { "Command": "stats",           "Aliases": [ "mystats" ],  "Permission": "" },
      "settings":        { "Command": "settings",        "Aliases": [ "options" ],  "Permission": "" },
      "resetmyrank":     { "Command": "resetmyrank",     "Aliases": [],             "Permission": "" },
      "togglepointmsg":  { "Command": "togglepointmsg",  "Aliases": [],             "Permission": "" },
      "setpoints":       { "Command": "setpoints",       "Aliases": [],             "Permission": "ranks.admin" },
      "givepoints":      { "Command": "givepoints",      "Aliases": [],             "Permission": "ranks.admin" },
      "removepoints":    { "Command": "removepoints",    "Aliases": [],             "Permission": "ranks.admin" },
      "resetrank":       { "Command": "resetrank",       "Aliases": [],             "Permission": "ranks.admin" }
    }
  }
}
```

---

## Customising

| Change | How |
|--------|-----|
| Rename | Set `Command` to the new name |
| Remove | Set `Command` to `""` |
| Add an alias | Append to `Aliases` |
| Change permission | Set `Permission`, or `""` for everyone |

The configuration binder appends file entries onto the model defaults, so a default alias cannot be removed by deleting its line — override the whole `Aliases` list instead.

---

## Module commands

| Command | Aliases | Module |
|---------|---------|--------|
| `!weaponstats` | `!ws` | [Ranks_WeaponStats](Module-WeaponStats) |
| `!combos` | `!mycombos` | [Ranks_CustomCombos](Module-CustomCombos) |
| `!prestige` | `!myprestige` | [Ranks_Prestige](Module-Prestige) |

Each module keeps its own `commands.jsonc` in its own plugin directory. `Ranks_EloPoints` registers no commands — it writes the rating into core's points, so `!rank` and `!top` already show it.
