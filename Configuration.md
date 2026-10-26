# Configuration

`config.jsonc` holds everything except point values, the ladder and command names. Those have their
own files — see [Points and Events](Points-And-Events), [Rank Ladder](Rank-Ladder) and
[Commands](Commands).

Every file is watched. **Save it and the change applies**, with no restart and no map change.

> [!NOTE]
> **Two settings are restart-only**: `Database.TablePrefix` and `Database.TableSuffix`. They point
> the server at a different table set and migrate nothing, so saving them appears to do nothing
> until the server restarts. Command **names** are restart-only for the same kind of reason — see
> [Commands](Commands).

---

## Default file

<details open>
<summary>Default <code>config.jsonc</code></summary>

```jsonc
{
  "Ranks": {
    "Database": {
      "Connection": "default",
      "TablePrefix": "",
      "TableSuffix": "",
      "SaveIntervalSeconds": 300,
      "PurgeDays": 0,
      "MaintenanceIntervalHours": 0
    },
    "Rank": {
      "UseCoreRankingLogic": true,
      "MinPlayers": 4,
      "MinPoints": 0,
      "StartPoints": 0,
      "WarmupPoints": false,
      "PointsForBots": false,
      "FfaMode": false
    },
    "Scoreboard": {
      "RankMode": "Premier",
      "ScoreSync": false,
      "Clantags": true,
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
      "ShowPlayerNames": false,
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

</details>

---

## Database

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Database.Connection` | string | `"default"` | Entry in SwiftlyS2's `configs/database.jsonc` |
| `Database.TablePrefix` | string | `""` | Prepended to every table name. **Restart-only** |
| `Database.TableSuffix` | string | `""` | Appended to every table name. **Restart-only** |
| `Database.SaveIntervalSeconds` | int | `300` | How often resident records are written |
| `Database.PurgeDays` | int | `0` | Delete players unseen for this many days; `0` disables |
| `Database.MaintenanceIntervalHours` | int | `0` | How often maintenance runs; `0` disables |

Full detail, including how prefixes let several servers share one database:
**[Database](Database)**.

---

## Rank

The gates that decide **when** play is worth paying for.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Rank.UseCoreRankingLogic` | bool | `true` | `false` turns core into a host: it awards nothing, but keeps stats, ladder, scoreboard and commands |
| `Rank.MinPlayers` | int | `4` | Minimum humans on the server before anything is awarded |
| `Rank.MinPoints` | int | `0` | Floor a player cannot fall below |
| `Rank.StartPoints` | int | `0` | Points a new player begins with |
| `Rank.WarmupPoints` | bool | `false` | Count warmup at all — `false` discards warmup deaths entirely |
| `Rank.PointsForBots` | bool | `false` | Count kills, deaths and assists involving bots |
| `Rank.FfaMode` | bool | `false` | Suppress team-damage penalties on free-for-all servers |

> [!WARNING]
> **`MinPlayers` is the single most common "the plugin is broken" report.** At the default of `4`,
> a server with three humans awards nothing at all. That is intended — it stops two friends farming
> an empty server — but it looks identical to a failed install.

### `UseCoreRankingLogic`

Set this to `false` **only** when an absolute module such as
[Ranks_EloPoints](Module-EloPoints) is installed. Core then stops scoring and the module becomes
the only thing writing points, while core keeps persistence, the ladder, the scoreboard and the
commands.

Leaving it `true` alongside an absolute module means both write the same column, and the number
means neither thing.

### The gates are not all alike

`MinPlayers` and `FfaMode` suppress the **award** and still record the kill — it happened between
real players. `WarmupPoints` and `PointsForBots` **discard the death event outright**: no counters,
no killstreak, no module claim. A warmup round is not the match, and a bot is not a player.

See [Points and Events](Points-And-Events#gates) for exactly what each one stops.

---

## Scoreboard

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Scoreboard.RankMode` | string | `"Premier"` | `Off`, `Premier`, `Competitive`, `Wingman`, `DangerZone` or `Custom` |
| `Scoreboard.ScoreSync` | bool | `false` | Overwrite the scoreboard's score column with the point total |
| `Scoreboard.Clantags` | bool | `true` | Write the tier's tag into the clan-tag field |
| `Scoreboard.SkillGroupOffset` | int | `0` | Shifts the icon; Competitive, Wingman and Danger Zone only |
| `Scoreboard.CustomRankBase` | int | `0` | Icon number the **lowest** tier maps to; Custom mode only |
| `Scoreboard.CustomRankMax` | int | `18` | **Ladder position** past which every higher tier shares one icon; Custom mode only |
| `Scoreboard.CustomRankMargin` | int | `0` | Subtracted from every mapped number; Custom mode only |

Picking a mode, and the full walkthrough for shipping your own icon set:
**[Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons)**.

> [!NOTE]
> **`ScoreSync` overwrites the scoreboard's score column**, which normally shows kills. Players
> notice. It suits servers where points *are* the score, and confuses everyone else.

---

## Points

How awards are scaled and announced. **What each event is worth** lives in `points.jsonc` —
see [Points and Events](Points-And-Events).

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Points.DynamicKillPoints` | bool | `true` | Scale a kill by the rank gap between the two players |
| `Points.DynamicKillMin` | double | `0.5` | Floor of that scaling |
| `Points.DynamicKillMax` | double | `3.0` | Ceiling of that scaling |
| `Points.DynamicDeathPoints` | bool | `true` | Scale a death penalty the same way |
| `Points.DynamicDeathMin` | double | `0.5` | Floor |
| `Points.DynamicDeathMax` | double | `3.0` | Ceiling |
| `Points.LongDistanceUnits` | int | `2000` | Distance at which `core.long_distance` pays; 2000 units ≈ 50 m |
| `Points.SecondsBetweenKills` | int | `0` | Killstreak window; `0` means a streak only ends at round end |
| `Points.KillstreakResetOnRoundEnd` | bool | `true` | Clear streaks when the round ends |
| `Points.ShowPlayerNames` | bool | `false` | Name the counterparty in point messages |
| `Points.KillStreaksEnabled` | bool | `true` | Award the eleven killstreak tiers at all |
| `Points.RoundEndSummary` | bool | `false` | Batch point lines into one round-end summary |
| `Points.ShowPointMessages` | bool | `true` | Server-wide default for point messages |
| `Points.ShowRankChangeMessages` | bool | `true` | Announce promotions and demotions |

### Dynamic scaling

With `DynamicKillPoints` on, killing someone far above you pays more than the configured value, and
farming someone far below pays less — bounded by `DynamicKillMin` and `DynamicKillMax`. Two evenly
matched players trade the configured value exactly.

Deaths scale the same way: dying to a much stronger player costs less than being killed by someone
far below you.

> [!NOTE]
> **The bounds are multipliers, not point values.** At the defaults a kill is worth between
> **0.5×** and **3×** its configured value. Setting `DynamicKillMax` to `30` does not cap a kill at
> 30 points — it caps it at thirty times the configured price.

### Chat noise

Three settings decide how loud the plugin is, and they stack:

1. `ShowPointMessages` — the server-wide default.
2. `RoundEndSummary` — batches lines into one message per round instead of one per event.
3. The player's own `!togglepointmsg`, which **overrides** the server default for that player.

On a busy server, `RoundEndSummary: true` is usually the right answer — one line per round rather
than one per kill.

---

## VIP

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Vip.Multiplier` | double | `1.25` | Applied to every core award for flag holders |
| `Vip.Flags` | array | `["@ranks/vip"]` | Flags that earn the multiplier |

The multiplier applies to **core's own awards only**. A module that wants to honour VIP applies it
itself — core does not reach into module scoring.

> [!NOTE]
> **The default flag is namespaced and nobody holds it yet.** `@ranks/vip` is a placeholder so the
> feature is off until you point it at a flag your permission setup actually grants. It cannot be
> emptied — an empty list would make every player a VIP.

---

## General

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `General.DetailedLogging` | bool | `false` | Narrate expected flow; warnings and errors always print |

Turn this on when diagnosing "why did this player not get points". It reports each award and the
gate that refused it. Leave it off in production — it is per-event, and it is loud.

---

## Next steps

- [Points and Events](Points-And-Events) — price each action
- [Rank Ladder](Rank-Ladder) — set the tiers
- [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons) — pick how ranks are drawn
- [Database](Database) — prefixes, purging, maintenance
