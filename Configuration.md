# Configuration

Created on first start in `addons/swiftlys2/configs/plugins/Ranks/`:

| File | Holds |
|------|-------|
| `config.jsonc` | The settings on this page |
| `points.jsonc` | Points per event — [Points and Events](Points-And-Events) |
| `ranks.jsonc` | The rank ladder — [Rank Ladder](Rank-Ladder) |
| `commands.jsonc` | Command names, aliases and permissions — [Commands](Commands#commandsjsonc) |

Changes apply on save. **Restart needed** for `Database.Connection`, `Database.TablePrefix`, `Database.TableSuffix`, `Database.SaveIntervalSeconds` and anything in `commands.jsonc`.

Out-of-range numbers are clamped, with a warning in the console.

---

## Default file

```jsonc
{
  "Ranks": {
    "Database": {
      "Connection": "default",
      "TablePrefix": "",
      "TableSuffix": "",
      "SaveIntervalSeconds": 300,
      "PurgeDays": 0,
      "VirtualPurgeMode": 0,
      "VirtualPurgeDays": 0,
      "MaintenanceIntervalHours": 0
    },
    "Rank": {
      "UseCoreRankingLogic": true,
      "MinPlayers": 4,
      "MinPoints": 0,
      "StartPoints": 0,
      "WarmupPoints": false,
      "BotsEnabled": false,
      "FfaMode": false
    },
    "Scoreboard": {
      "RankMode": 1,
      "ScoreSync": false,
      "Clantags": false,
      "SkillGroupOffset": 0,
      "CustomRankBase": 0,
      "CustomRankMax": 18,
      "CustomRankMargin": 0,
      "CustomRankStep": 1,
      "Reveal": {
        "OnRoundStart": true,
        "OnPlayerJoin": true,
        "OnRankChange": true,
        "JoinDelaySeconds": 2.0
      }
    },
    "Points": {
      "DynamicKillPoints": true,
      "DynamicKillMin": 0.5,
      "DynamicKillMax": 3.0,
      "DynamicDeathPoints": true,
      "DynamicDeathMin": 0.5,
      "DynamicDeathMax": 3.0,
      "LongDistanceUnits": 2000,
      "SecondsBetweenKills": 0,
      "KillstreakResetOnRoundEnd": true,
      "KillStreaksEnabled": true,
      "RoundEndSummary": false,
      "ShowPointMessages": true,
      "ShowRankChangeMessages": true
    },
    "Vip": {
      "Multiplier": 1.25,
      "Flags": [ "@ranks/vip" ]
    },
    "General": {
      "DetailedLogging": false
    }
  }
}
```

---

## Database

| Setting | Default | Description |
|---------|---------|-------------|
| `Connection` | `"default"` | Connection name from SwiftlyS2's `configs/database.jsonc` |
| `TablePrefix` | `""` | Added before table names. Letters, digits and `_` only |
| `TableSuffix` | `""` | Added after table names. Letters, digits and `_` only |
| `SaveIntervalSeconds` | `300` | Autosave interval |
| `PurgeDays` | `0` | Delete players inactive this many days. `0` = never |
| `VirtualPurgeMode` | `0` | Seasons: `0` every `VirtualPurgeDays` days, `1` monthly |
| `VirtualPurgeDays` | `0` | Season length in days, for mode `0`. `0` = no seasons |
| `MaintenanceIntervalHours` | `0` | Repeat the purge every N hours, while the server is empty. `0` = server start only |

Seasons, purging and multi-server setups: [Database](Database).

---

## Rank

| Setting | Default | Description |
|---------|---------|-------------|
| `UseCoreRankingLogic` | `true` | Core awards points. Ignored while an absolute module such as EloPoints runs — it scores instead |
| `MinPlayers` | `4` | Humans online, spectators included, before anything is recorded |
| `MinPoints` | `0` | Points never drop below this |
| `StartPoints` | `0` | Points for new players and each new season |
| `WarmupPoints` | `false` | Record during warmup |
| `BotsEnabled` | `false` | Record kills and deaths involving bots. `false` also pauses recording while a team is all bots |
| `FfaMode` | `false` | Free-for-all: teammate kills count as normal kills |

Playtime is always recorded, regardless of these.

---

## Scoreboard

| Setting | Default | Description |
|---------|---------|-------------|
| `RankMode` | `1` | `0` Off, `1` Premier, `2` Competitive, `3` Wingman, `4` Custom |
| `ScoreSync` | `false` | Show points in the score column |
| `Clantags` | `false` | Show the rank's `Tag` as clan tag |
| `SkillGroupOffset` | `0` | Shift icons by this many. Competitive and Wingman |
| `CustomRankBase` | `0` | Icon number of the lowest rank. Custom |
| `CustomRankMax` | `18` | Rank position after which the icon stops changing. Custom |
| `CustomRankMargin` | `0` | Rank positions skipped before the first icon. Custom |
| `CustomRankStep` | `1` | Icon numbers between ranks. Custom |

Icons need `FollowCS2ServerGuidelines` off — see [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons).

### Scoreboard.Reveal

Shows every player's rank icon to everyone.

| Setting | Default | Description |
|---------|---------|-------------|
| `OnRoundStart` | `true` | Send at every round start |
| `OnPlayerJoin` | `true` | Send to joining players |
| `OnRankChange` | `true` | Send when someone's rank changes |
| `JoinDelaySeconds` | `2.0` | Delay before sending to a joining player. `0`–`30` |

---

## Points

| Setting | Default | Description |
|---------|---------|-------------|
| `DynamicKillPoints` | `true` | Scale `kill` points by the rank gap |
| `DynamicKillMin` | `0.5` | Kill multiplier at the weakest victim |
| `DynamicKillMax` | `3.0` | Kill multiplier at the strongest victim |
| `DynamicDeathPoints` | `true` | Scale `death` points by the rank gap |
| `DynamicDeathMin` | `0.5` | Death multiplier at the strongest killer |
| `DynamicDeathMax` | `3.0` | Death multiplier at the weakest killer |
| `LongDistanceUnits` | `2000` | Distance that counts as `long_distance` (~50 m) |
| `SecondsBetweenKills` | `0` | Max seconds between killstreak kills. `0` = no limit |
| `KillstreakResetOnRoundEnd` | `true` | Reset killstreaks at round end |
| `KillStreaksEnabled` | `true` | Award killstreaks |
| `RoundEndSummary` | `false` | One points message per round instead of one per event |
| `ShowPointMessages` | `true` | Points messages in chat. `false` = off for everyone |
| `ShowRankChangeMessages` | `true` | Announce rank ups and downs |

Players can turn their own point messages off under `!rank` → Settings.

---

## Vip

| Setting | Default | Description |
|---------|---------|-------------|
| `Multiplier` | `1.25` | VIP multiplier on event points |
| `Flags` | `["@ranks/vip"]` | Permissions that make a player VIP. `[]` = nobody |

---

## General

| Setting | Default | Description |
|---------|---------|-------------|
| `DetailedLogging` | `false` | Extra console logging |
