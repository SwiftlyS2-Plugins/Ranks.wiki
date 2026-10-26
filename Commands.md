# Commands

Every name, alias and permission below is editable in `commands.jsonc`. Nothing is hardcoded.

---

## Player Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!rank` | `!myrank` | None | Your rank, points and position |
| `!ranks` | `!ranklist` | None | The full ladder |
| `!resetmyrank` | - | None | Reset your own rank to the starting points |
| `!settings` | `!options` | None | Per-player preferences menu |
| `!stats` | `!mystats` | None | Your lifetime counters |
| `!togglepointmsg` | - | None | Turn your own point messages on or off |
| `!top` | `!ranktop` | None | The leaderboard |

## Admin Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!givepoints <player> <amount>` | - | `ranks.admin` | Add points to a player |
| `!removepoints <player> <amount>` | - | `ranks.admin` | Subtract points from a player |
| `!resetrank <player>` | - | `ranks.admin` | Reset a player's rank |
| `!setpoints <player> <amount>` | - | `ranks.admin` | Set a player's points outright |

Admin commands move points through the same pipeline as any award, so they fire the API's
`PointsChanging` / `PointsChanged` events and a module sees them like anything else.

---

## Customising commands

Config file: `commands.jsonc`

<details open>
<summary>Default <code>commands.jsonc</code></summary>

```jsonc
{
  "Commands": {
    "All": {
      "rank":           { "Command": "rank",           "Aliases": [ "myrank" ],   "Permission": "" },
      "ranks":          { "Command": "ranks",          "Aliases": [ "ranklist" ], "Permission": "" },
      "top":            { "Command": "top",            "Aliases": [ "ranktop" ],  "Permission": "" },
      "stats":          { "Command": "stats",          "Aliases": [ "mystats" ],  "Permission": "" },
      "settings":       { "Command": "settings",       "Aliases": [ "options" ],  "Permission": "" },
      "resetmyrank":    { "Command": "resetmyrank",    "Aliases": [],             "Permission": "" },
      "togglepointmsg": { "Command": "togglepointmsg", "Aliases": [],             "Permission": "" },

      "setpoints":      { "Command": "setpoints",      "Aliases": [], "Permission": "ranks.admin" },
      "givepoints":     { "Command": "givepoints",     "Aliases": [], "Permission": "ranks.admin" },
      "removepoints":   { "Command": "removepoints",   "Aliases": [], "Permission": "ranks.admin" },
      "resetrank":      { "Command": "resetrank",      "Aliases": [], "Permission": "ranks.admin" }
    }
  }
}
```

</details>

### The three fields

| Field | Meaning |
|-------|---------|
| `Command` | The chat trigger, without the `!`. **Set it to `""` to remove the command entirely.** |
| `Aliases` | Extra triggers for the same command |
| `Permission` | Required permission. `""` means everyone |

### Renaming a command

Change `Command` and restart.

> [!NOTE]
> **Command names are the one setting that is not live-reloaded.** Renaming needs the old
> registration dropped, which only happens on load. Every other file in this plugin applies on save.

### Removing a command

Set its `Command` to `""`. The command, and all its aliases, disappear.

### Aliases are appended, not replaced

> [!WARNING]
> **You cannot remove a built-in alias by deleting its line.** The config binder *appends* the
> file's entries onto the model's own defaults, so the default comes back. Core de-duplicates the
> result, so the shipped file listing each alias once is harmless — but an alias you do not want has
> to be re-pointed at another command, or the whole command removed with `Command: ""`.

---

## Permissions

Admin commands ship behind `ranks.admin`. Grant it through SwiftlyS2's permission system.

The permission string is just text — set it to anything your setup already uses, or clear it to
`""` to make a command public. There is no separate "admin" concept inside Ranks.

---

## Module commands

Modules register their own commands and **do not** appear in core's `!rank` menu. That is
deliberate: core's menus are fixed, because composing them from whatever happens to be installed
would invert the dependency.

| Command | Module |
|---------|--------|
| `!weaponstats` | [Ranks_WeaponStats](Module-WeaponStats) |
| `!combos` | [Ranks_CustomCombos](Module-CustomCombos) |
| `!prestige` | [Ranks_Prestige](Module-Prestige) |

[Ranks_EloPoints](Module-EloPoints) registers none — it writes its rating into core's points, so
`!rank` and `!top` already show it.

---

## Next steps

- [Configuration](Configuration) — the rest of the settings
- [Troubleshooting](Troubleshooting) — when a command does nothing
