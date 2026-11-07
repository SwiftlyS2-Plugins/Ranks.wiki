# Configuration

Core generates four files in `addons/swiftlys2/plugins/Ranks/` on first load:

| File | Holds |
|------|-------|
| `config.jsonc` | Everything below |
| `points.jsonc` | Point values per event — see [Points and Events](Points-And-Events) |
| `ranks.jsonc` | The rank ladder — see [Rank Ladder](Rank-Ladder) |
| `commands.jsonc` | Command names, aliases and permissions — see [Commands](Commands) |

Every file is watched. Save it and the change applies. `Database.TablePrefix`, `Database.TableSuffix` and command **names** are restart-only.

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
      "CustomRankMargin": 0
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

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Connection` | string | `"default"` | Entry in SwiftlyS2's `configs/database.jsonc`. An unknown name fails startup |
| `TablePrefix` | string | `""` | Prepended to every table name. Restart-only |
| `TableSuffix` | string | `""` | Appended to every table name. Restart-only |
| `SaveIntervalSeconds` | int | `300` | Flush interval. Disconnect, map change and round end always flush |
| `PurgeDays` | int | `0` | Delete players unseen for this many days. `0` disables |
| `VirtualPurgeMode` | int | `0` | `0` a new season every `VirtualPurgeDays` days, none while that is `0`. `1` a new season at 00:00 UTC on the 1st of every month. Same value on every server sharing the database |
| `VirtualPurgeDays` | int | `0` | Start a new season every this many days: ranks and statistics restart at `Rank.StartPoints`, past seasons are kept. `0` disables. Under `VirtualPurgeMode` `1` it only dates the end of a season begun under `0`. Same value on every server sharing the database |
| `MaintenanceIntervalHours` | int | `0` | Maintenance pass interval. `0` disables |

See [Database](Database#seasons).

---

## Rank

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `UseCoreRankingLogic` | bool | `true` | `false` stops core scoring; required by an absolute module |
| `MinPlayers` | int | `4` | Minimum humans before points are awarded. Stats still count |
| `MinPoints` | int | `0` | Floor a player cannot fall below |
| `StartPoints` | int | `0` | Points a new player starts with |
| `WarmupPoints` | bool | `false` | Count warmup. `false` discards the whole death event, stats included |
| `BotsEnabled` | bool | `false` | Count bot kills and deaths. `false` discards the whole death event |
| `FfaMode` | bool | `false` | Suppresses team-damage penalties |

---

## Scoreboard

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `RankMode` | int | `1` | `0` Off, `1` Premier, `2` Competitive, `3` Wingman, `4` Custom |
| `ScoreSync` | bool | `false` | Mirror points into the scoreboard score column |
| `Clantags` | bool | `false` | Write the tier's `Tag` into the clan tag |
| `SkillGroupOffset` | int | `0` | Shifts the icon. Competitive and Wingman only |
| `CustomRankBase` | int | `0` | Icon number the lowest tier maps to. Custom only |
| `CustomRankMax` | int | `18` | Rank ladder position past which tiers share one icon. Custom only |
| `CustomRankMargin` | int | `0` | Subtracted from every mapped number. Custom only |

Rank icons need `FollowCS2ServerGuidelines` set to `false` in SwiftlyS2's [core config](https://swiftlys2.net/docs/resources/core-config#global-settings). See [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons).

### Scoreboard.Reveal

Makes every player's rank icon visible to everyone, not just their own and their friends'. See [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons#revealing-everyones-rank).

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `OnRoundStart` | bool | `true` | Re-broadcast at the start of every round |
| `OnPlayerJoin` | bool | `true` | Send to a player as they join |
| `OnRankChange` | bool | `true` | Re-broadcast when a player's rank changes |
| `JoinDelaySeconds` | float | `2.0` | Seconds to wait before sending to a joining player. Clamped `0`–`30` |

---

## Points

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `DynamicKillPoints` | bool | `true` | Scale kills by the rank gap |
| `DynamicKillMin` | double | `0.5` | Multiplier against the weakest victim |
| `DynamicKillMax` | double | `3.0` | Multiplier against the strongest victim |
| `DynamicDeathPoints` | bool | `true` | Scale deaths by the rank gap |
| `DynamicDeathMin` | double | `0.5` | Multiplier against the strongest attacker |
| `DynamicDeathMax` | double | `3.0` | Multiplier against the weakest attacker |
| `LongDistanceUnits` | int | `2000` | Distance that counts as `long_distance`. ~50 m |
| `SecondsBetweenKills` | int | `0` | Killstreak window. `0` = no time limit |
| `KillstreakResetOnRoundEnd` | bool | `true` | Clear streaks at round end |
| `KillStreaksEnabled` | bool | `true` | Award killstreak tiers |
| `RoundEndSummary` | bool | `false` | One message per round instead of one per action |
| `ShowPointMessages` | bool | `true` | Server default for point messages. Each player can override it under **Settings** in the `!rank` menu. |
| `ShowRankChangeMessages` | bool | `true` | Announce promotions and demotions |

---

## Vip

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Multiplier` | double | `1.25` | Applied to core's awards for flag holders |
| `Flags` | string[] | `["@ranks/vip"]` | Holding any one grants VIP. The list in the file replaces the default; `[]` grants VIP to nobody |

---

## General

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `DetailedLogging` | bool | `false` | Narrates expected flow. Warnings and errors print regardless |
