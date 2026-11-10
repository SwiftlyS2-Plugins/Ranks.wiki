# Ranks_Prestige

Prestige levels. Past a level's threshold the scoreboard counts points from that threshold, so ranks start over, with a `[P1]` tag prefix. Stored points keep climbing. **Kind: display** — awards no points, adds no tables. Seasons need Ranks 1.1.0+.

Example: 85 000 points with prestige 2 at 80 000 shows `5 000`, the rank for 5 000, and `[P2] `. `!rank`, `!top` and the database still show 85 000.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!prestige` | `!myprestige` | None | Your prestige level and points to the next one |

Also under `!rank` → Statistics. See [Menus](Menus).

---

## Configuration

`addons/swiftlys2/configs/plugins/Ranks_Prestige/config.jsonc`

```jsonc
{
  "Prestige": {
    "Enabled": true,
    "TagPrefix": "[P{0}] ",
    "Levels": [
      {
        "Level": 1,
        "MinimumPoints": 40000,
        "RankMode": ""
      },
      {
        "Level": 2,
        "MinimumPoints": 80000,
        "RankMode": ""
      },
      {
        "Level": 3,
        "MinimumPoints": 120000,
        "RankMode": ""
      },
      {
        "Level": 4,
        "MinimumPoints": 160000,
        "RankMode": ""
      },
      {
        "Level": 5,
        "MinimumPoints": 200000,
        "RankMode": ""
      }
    ],
    "DetailedLogging": false
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | `false` turns prestige off without uninstalling |
| `TagPrefix` | `"[P{0}] "` | Added before the clan tag; needs core's `Scoreboard.Clantags`. `{0}` = level. `""` = none |
| `Levels` | 5 levels | The prestige levels |
| `Levels[].Level` | — | Number shown. Unique, above `0` |
| `Levels[].MinimumPoints` | — | Points where the level starts, and the amount taken off the display. Unique, above `0` |
| `Levels[].RankMode` | `""` | Scoreboard mode for this level: `Premier`, `Competitive`, `Wingman` or `Custom`. `""` = core's |
| `DetailedLogging` | `false` | Extra console logging |

Put the first level near your ladder's top rank. Changing a threshold moves players at once, up or down.

### Per-level scoreboard modes

```jsonc
{
  "Prestige": {
    "Levels": [
      {
        "Level": 1,
        "MinimumPoints": 40000,
        "RankMode": ""
      },
      {
        "Level": 2,
        "MinimumPoints": 80000,
        "RankMode": "Competitive"
      },
      {
        "Level": 3,
        "MinimumPoints": 120000,
        "RankMode": "Wingman"
      },
      {
        "Level": 4,
        "MinimumPoints": 160000,
        "RankMode": "Custom"
      }
    ]
  }
}
```

`Custom` uses core's `Scoreboard.CustomRankBase`, `CustomRankMax`, `CustomRankMargin` and `CustomRankStep`.

---

## Seasons

A new season resets points, so prestige restarts with it.

---

## API

Publishes `Ranks.Prestige.Api.v1`. Reference `resources/exports/Ranks_Prestige.Contract.dll` from the release zip with `Private="false"`.

```csharp
public interface IPrestigeApi
{
    const string InterfaceKey = "Ranks.Prestige.Api.v1";

    bool IsEnabled { get; }
    PrestigeProgress? GetProgress(ulong steamId);
}

public sealed record PrestigeProgress(int Level, int Points, int? NextLevelPoints);
```

- `GetProgress` is what `!prestige` shows: `Level` `0` below the first level, `Points` the real total, `NextLevelPoints` `null` at the top.
- Answers only for connected players; `null` while `Enabled` is `false` or Ranks is missing.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Nobody reaches a prestige | Thresholds too high for your scoring | Lower `MinimumPoints`; check `!rank` for real totals |
| The tag shows `[P{0}]` literally | `TagPrefix` lost its `{0}` | Restore `{0}` |
| No tag prefix appears | Core's `Scoreboard.Clantags` is `false` | Enable it in core's config |
| The scoreboard mode never changes | `Levels[].RankMode` empty or misspelled | Use an exact name |
| A level was dropped at startup | Duplicate `MinimumPoints`, or a value at or below `0` | The console names the reason |
| `!rank` disagrees with the scoreboard | Prestige changes only the scoreboard | Expected — `!rank` shows the real total |
