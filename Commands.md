# Commands

Names, aliases and permissions live in `commands.jsonc`. An empty `Command` removes the command. Name changes are restart-only.

---

## Player commands

Every one opens a branch of the **Ranks menu** — they are shortcuts, not separate
screens. See [Menus](Menus) for the tree.

| Command | Aliases | Opens |
|---------|---------|-------|
| `!rank` | `!myrank` | The root menu |
| `!ranks` | `!ranklist` | The configured rank ladder |
| `!top` | `!ranktop` | Leaderboard |
| `!stats` | `!mystats` | Statistics |
| `!resetmyrank` | — | Reset your own points (two-step confirmation) |

**Preferences and help have no command.** Both are categories on the root menu:
`!rank` → Settings, `!rank` → Help. `!settings` and `!togglepointmsg` were
removed — the point-message toggle is a row under Settings.

`!resetmyrank` keeps its command because it also works from the server console,
where there is no menu.

## Admin commands

All require the `ranks.admin` permission.

| Command | Description |
|---------|-------------|
| `!setpoints <target> <amount>` | Set a player's points to an absolute value |
| `!givepoints <target> <amount>` | Add points to a player |
| `!removepoints <target> <amount>` | Subtract points from a player |
| `!resetrank <target>` | Reset a player's points |

`<target>` is one of:

| Form | Example |
|------|---------|
| Name, or part of one | `!givepoints pauli 500` |
| SteamID64, `STEAM_X:Y:Z` or `[U:1:N]` | `!givepoints 76561198000000000 500` |
| The id `status` lists, with or without `#` | `!givepoints 3 500` |
| `@me`, `@all`, `@t`, `@ct`, `@spec`, `@alive`, `@dead` or `@aim` | `!givepoints @ct 500` |

A name, SteamID or id must match exactly one connected player. An exact name wins over a
partial one; a partial name matching several players changes nothing — type more of it.
Names with spaces work with or without quotes.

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
      "resetmyrank":     { "Command": "resetmyrank",     "Aliases": [],             "Permission": "" },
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
| Replace or remove an alias | Edit `Aliases`; the list in the file is the whole list, and `[]` leaves none |
| Change permission | Set `Permission`, or `""` for everyone |

A command missing from `All` keeps its shipped name, aliases and permission.

---

## Module commands

| Command | Aliases | Module |
|---------|---------|--------|
| `!weaponstats` | `!ws` | [Ranks_WeaponStats](Module-WeaponStats) |
| `!combos` | `!mycombos` | [Ranks_CustomCombos](Module-CustomCombos) |
| `!prestige` | `!myprestige` | [Ranks_Prestige](Module-Prestige) |

Each module keeps its own `commands.jsonc` in its own plugin directory. `Ranks_EloPoints` registers no commands — it writes the rating into core's points, so `!rank` and `!top` already show it.
