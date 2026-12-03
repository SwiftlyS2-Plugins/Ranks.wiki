# Commands

Chat: `!rank` (or `/rank`). Console: `sw_rank`.

---

## Player commands

| Command | Aliases | Description |
|---------|---------|-------------|
| `!rank` | `!myrank` | Open the Ranks menu |
| `!ranks` | `!ranklist` | List all ranks |
| `!top` | `!ranktop` | Points leaderboard |
| `!ttop` | `!timetop`, `!toptime` | Playtime leaderboard, plus your position in chat |
| `!stats` | `!mystats` | Your statistics |
| `!mytime` | `!playtime`, `!servertime` | Your playtime, in chat |
| `!resetmyrank` | — | Wipe your points, stats and playtime. Run twice within 15 s to confirm |

Settings and help have no command — they're in the `!rank` menu. See [Menus](Menus).

---

## Admin commands

Permission: `ranks.admin`.

| Command | Description |
|---------|-------------|
| `!setpoints <target> <amount>` | Set points |
| `!givepoints <target> <amount>` | Add points |
| `!removepoints <target> <amount>` | Remove points |
| `!resetrank <target>` | Wipe points, stats and playtime |

| Target | Example |
|--------|---------|
| Name, or part of one | `!givepoints kestrel 500` |
| SteamID64, `STEAM_X:Y:Z` or `[U:1:N]` | `!givepoints 76561198000000000 500` |
| `status` id, with or without `#` | `!givepoints 3 500` |
| `@me`, `@all`, `@t`, `@ct`, `@spec`, `@alive`, `@dead`, `@aim` | `!givepoints @ct 500` |

A name, SteamID or id must match exactly one player.

With [seasons](Database#seasons) on, resets clear the current season only. With [Ranks_EloPoints](Module-EloPoints#admin-commands), the three point commands change the player's rating too.

---

## Module commands

| Command | Aliases | Description | Module |
|---------|---------|-------------|--------|
| `!weaponstats` | `!ws` | Your per-weapon stats | [Ranks_WeaponStats](Module-WeaponStats) |
| `!combos` | `!mycombos` | Your combos | [Ranks_CustomCombos](Module-CustomCombos) |
| `!prestige` | `!myprestige` | Your prestige level | [Ranks_Prestige](Module-Prestige) |

Each module has its own `commands.jsonc` in its config folder. `Ranks_EloPoints` has no commands.

---

## commands.jsonc

`addons/swiftlys2/configs/plugins/Ranks/commands.jsonc`. **Restart after editing.**

```jsonc
{
  "Commands": {
    "All": {
      "rank": {
        "Command": "rank",
        "Aliases": [ "myrank" ],
        "Permission": ""
      },
      "ranks": {
        "Command": "ranks",
        "Aliases": [ "ranklist" ],
        "Permission": ""
      },
      "top": {
        "Command": "top",
        "Aliases": [ "ranktop" ],
        "Permission": ""
      },
      "stats": {
        "Command": "stats",
        "Aliases": [ "mystats" ],
        "Permission": ""
      },
      "mytime": {
        "Command": "mytime",
        "Aliases": [ "playtime", "servertime" ],
        "Permission": ""
      },
      "ttop": {
        "Command": "ttop",
        "Aliases": [ "timetop", "toptime" ],
        "Permission": ""
      },
      "resetmyrank": {
        "Command": "resetmyrank",
        "Aliases": [],
        "Permission": ""
      },
      "setpoints": {
        "Command": "setpoints",
        "Aliases": [],
        "Permission": "ranks.admin"
      },
      "givepoints": {
        "Command": "givepoints",
        "Aliases": [],
        "Permission": "ranks.admin"
      },
      "removepoints": {
        "Command": "removepoints",
        "Aliases": [],
        "Permission": "ranks.admin"
      },
      "resetrank": {
        "Command": "resetrank",
        "Aliases": [],
        "Permission": "ranks.admin"
      }
    }
  }
}
```

| To | Do |
|----|----|
| Rename | Change `Command` |
| Remove | Set `Command` to `""` |
| Change aliases | Edit `Aliases`. `[]` = none |
| Change permission | Set `Permission`. `""` = everyone |

A command missing from the file keeps its defaults.
