# Ranks_Prestige

Prestige levels as a virtual point deduction. The scoreboard restarts at zero each prestige while the stored total keeps climbing.

**Kind: display** — awards no points, writes no tables, needs no migration. The level is derived from points core already stores.

A player on 85 000 points with prestige 2 opening at 80 000 sees `5 000` on the scoreboard, the tier and icon for 5 000, and a `[P2] ` tag prefix. `!rank`, `!top` and the database still show 85 000.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!prestige` | `!myprestige` | None | Your prestige level and points to the next one |

Also listed as **Prestige** under `!rank` → Statistics — the command is a shortcut to the same menu. See [Menus](Menus).

---

## Configuration

`addons/swiftlys2/plugins/Ranks_Prestige/config.jsonc`

```jsonc
{
  "Prestige": {
    "Enabled": true,
    "TagPrefix": "[P{0}] ",
    "Levels": [
      { "Level": 1, "MinimumPoints": 40000,  "RankMode": "" },
      { "Level": 2, "MinimumPoints": 80000,  "RankMode": "" },
      { "Level": 3, "MinimumPoints": 120000, "RankMode": "" },
      { "Level": 4, "MinimumPoints": 160000, "RankMode": "" },
      { "Level": 5, "MinimumPoints": 200000, "RankMode": "" }
    ],
    "DetailedLogging": false
  }
}
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Enabled` | bool | `true` | `false` clears every overlay without uninstalling |
| `TagPrefix` | string | `"[P{0}] "` | Prepended to core's clan tag. `{0}` is the level. Empty writes no prefix |
| `Levels` | array | 5 levels | The prestige steps |
| `Levels[].Level` | int | — | The number shown. Must be above zero |
| `Levels[].MinimumPoints` | int | — | Stored points this level opens at, **and** the amount deducted |
| `Levels[].RankMode` | string | `""` | `Premier`, `Competitive`, `Wingman` or `Custom`. Empty keeps core's mode |
| `DetailedLogging` | bool | `false` | Narrates expected flow |

`MinimumPoints` is both the threshold and the deduction — that is what makes the visible rank ladder restart. Size the first step near your rank ladder's top tier.

Thresholds must be unique and positive; duplicates are dropped at load. Changing one moves players immediately, in both directions, because the level is derived from current points rather than stored.

---

## Per-level scoreboard modes

```jsonc
{
  "Prestige": {
    "Levels": [
      { "Level": 1, "MinimumPoints": 40000,  "RankMode": "" },
      { "Level": 2, "MinimumPoints": 80000,  "RankMode": "Competitive" },
      { "Level": 3, "MinimumPoints": 120000, "RankMode": "Wingman" },
      { "Level": 4, "MinimumPoints": 160000, "RankMode": "Custom" }
    ]
  }
}
```

An empty `RankMode` keeps core's configured mode. `Custom` reads core's `Scoreboard.CustomRankBase` / `CustomRankMax` / `CustomRankMargin`. An unrecognised name falls back to core's mode.

---

## Behaviour

On player load, after every points change, when core starts a new season and when a player is reset, the module resolves the highest level the player's stored total reaches, subtracts that threshold, and hands core a display overlay. Core resolves the tier, icon and tag from the displayed total and skips the write when nothing changed.

Below the first threshold the overlay is cleared. Overlays are session-scoped and vanish on disconnect and unload. Config reloads re-resolve everyone present.

With core's [seasons](Database#seasons) on (`Database.VirtualPurgeMode` `1`, or `VirtualPurgeDays` set), each season resets everyone's points, so prestige restarts with it. Requires Ranks 1.1.0 or newer.

---

## API

Publishes `Ranks.Prestige.Api.v1`. `Ranks_Prestige.Contract.dll` ships in this module's release zip twice — under `resources/exports/`, the copy every other plugin binds to, and beside `Ranks_Prestige.dll`, so the module still loads when it is installed on an already-running server. Reference it with `Private="false"`.

```csharp
public interface IPrestigeApi
{
    const string InterfaceKey = "Ranks.Prestige.Api.v1";

    bool IsEnabled { get; }
    PrestigeProgress? GetProgress(ulong steamId);
}

public sealed record PrestigeProgress(int Level, int Points, int? NextLevelPoints);
```

`GetProgress` is what `!prestige` shows: `Level` is `0` below the first threshold, `Points` is the real total, and `NextLevelPoints` is the next level's `MinimumPoints`, or `null` at the top. It reads core's resident record, so it answers only for a loaded player, and returns `null` while `Enabled` is `false` or Ranks is absent.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Nobody reaches a prestige | Thresholds far above your scoring pace | Lower `MinimumPoints`; check `!rank` for real totals |
| The tag shows `[P{0}]` literally | `TagPrefix` lost its `{0}` placeholder | Restore `{0}` |
| No tag prefix appears | Core's `Scoreboard.Clantags` is `false` | Enable it in core's config |
| The scoreboard mode never changes | `Levels[].RankMode` empty or misspelled | Use an exact name |
| A level was dropped at startup | Duplicate `MinimumPoints`, or a value at or below zero | The log names the reason |
| `!rank` disagrees with the scoreboard | Working as designed | `!rank` is the real total |
