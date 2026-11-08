# Points and Events

`points.jsonc` (in `addons/swiftlys2/configs/plugins/Ranks/`) sets the points for each event.

- `0` turns an award off. Stats still count.
- Negative values are penalties. Points never drop below `Rank.MinPoints`.
- Bonuses stack: a knife headshot pays `kill` + `headshot` + `knife_kill`.
- A key left out of the file keeps its default.
- Changes apply to new events only; existing points are not recalculated.

```jsonc
{
  "Points": {
    "Values": {
      "kill": 2,
      "death": -3
    }
  }
}
```

---

## Events

| Key | Default | Awarded for |
|-----|---------|-------------|
| `kill` | `2` | Killing an enemy |
| `death` | `-3` | Being killed |
| `assist` | `1` | An assist |
| `assist_flash` | `1` | A flash assist |
| `headshot` | `3` | Headshot kill (bonus) |
| `suicide` | `0` | Killing yourself, or dying to the world |
| `team_kill` | `0` | Killing a teammate |
| `team_assist` | `0` | Assisting a teammate's death |
| `noscope` | `5` | No-scope kill (bonus) |
| `wallbang` | `4` | Kill through a wall (bonus) |
| `through_smoke` | `3` | Kill through smoke (bonus) |
| `blind_kill` | `3` | Kill while flashed (bonus) |
| `long_distance` | `3` | Kill from `Points.LongDistanceUnits` or further (bonus) |
| `knife_kill` | `5` | Knife kill (bonus) |
| `taser_kill` | `5` | Zeus kill (bonus) |
| `grenade_kill` | `5` | HE grenade kill (bonus) |
| `inferno_kill` | `5` | Molotov or incendiary kill (bonus) |
| `impact_kill` | `5` | World-damage kill credited to you (bonus) |
| `bomb_plant` | `10` | Planting the bomb |
| `bomb_defuse` | `10` | Defusing the bomb |
| `bomb_defuse_others` | `10` | Every other CT, when the bomb is defused |
| `bomb_exploded` | `10` | Every T, when the bomb explodes |
| `bomb_pickup` | `2` | Picking up the bomb |
| `bomb_drop` | `-2` | Dropping the bomb |
| `hostage_rescue` | `10` | Rescuing a hostage |
| `hostage_rescue_all` | `10` | Every CT, when all hostages are rescued |
| `hostage_hurt` | `0` | Hurting a hostage |
| `hostage_kill` | `-20` | Killing a hostage |
| `round_win` | `2` | Every player on the winning team |
| `round_lose` | `-2` | Every player on the losing team |
| `mvp` | `10` | Round MVP |
| `match_win` | `15` | Every player on the winning team, at match end |
| `match_lose` | `-5` | Every player on the losing team, at match end |

---

## Killstreaks

| Key | Default | Kills without dying |
|-----|---------|---------------------|
| `streak.double` | `5` | 2 |
| `streak.triple` | `6` | 3 |
| `streak.domination` | `7` | 4 |
| `streak.rampage` | `8` | 5 |
| `streak.mega` | `9` | 6 |
| `streak.ownage` | `10` | 7 |
| `streak.ultra` | `11` | 8 |
| `streak.killing_spree` | `12` | 9 |
| `streak.monster` | `13` | 10 |
| `streak.unstoppable` | `14` | 11 |
| `streak.godlike` | `15` | 12 or more |

---

## Related settings

In [`config.jsonc`](Configuration):

| Setting | Effect |
|---------|--------|
| `Rank.MinPlayers`, `Rank.WarmupPoints`, `Rank.BotsEnabled` | When nothing is recorded |
| `Rank.FfaMode` | Teammate kills count as kills |
| `Points.DynamicKillPoints`, `Points.DynamicDeathPoints` | Scale kill and death points by the rank gap |
| `Vip.Multiplier` | Bonus for VIPs |
| `Points.KillStreaksEnabled`, `Points.SecondsBetweenKills`, `Points.KillstreakResetOnRoundEnd` | Killstreaks |
| `Points.ShowPointMessages`, `Points.RoundEndSummary` | Chat messages |
