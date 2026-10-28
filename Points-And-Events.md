# Points and Events

`points.jsonc` prices every action core recognises. 44 entries: 33 named events and 11 killstreak tiers.

Attribute awards stack on the base kill. A knife headshot pays `kill` + `headshot` + `knife_kill` = 10 at the defaults.

Setting a value to `0` disables the award and its chat message, not the stat counter. Negative values are penalties, floored by `Rank.MinPoints`.

---

## Default file

```jsonc
{
  "Points": {
    "Values": {
      "kill": 2,
      "death": -3,
      "assist": 1,
      "assist_flash": 1,
      "headshot": 3,
      "suicide": 0,
      "team_kill": 0,
      "team_assist": 0,
      "noscope": 5,
      "wallbang": 4,
      "through_smoke": 3,
      "blind_kill": 3,
      "long_distance": 3,
      "knife_kill": 5,
      "taser_kill": 5,
      "grenade_kill": 5,
      "inferno_kill": 5,
      "impact_kill": 5,
      "bomb_plant": 10,
      "bomb_defuse": 10,
      "bomb_defuse_others": 10,
      "bomb_exploded": 10,
      "bomb_pickup": 2,
      "bomb_drop": -2,
      "hostage_rescue": 10,
      "hostage_rescue_all": 10,
      "hostage_hurt": 0,
      "hostage_kill": -20,
      "round_win": 2,
      "round_lose": -2,
      "mvp": 10,
      "match_win": 15,
      "match_lose": -5,

      "streak.double": 5,
      "streak.triple": 6,
      "streak.domination": 7,
      "streak.rampage": 8,
      "streak.mega": 9,
      "streak.ownage": 10,
      "streak.ultra": 11,
      "streak.killing_spree": 12,
      "streak.monster": 13,
      "streak.unstoppable": 14,
      "streak.godlike": 15
    }
  }
}
```

---

## Event groups

| Group | Events |
|-------|--------|
| Base | `kill`, `death`, `assist`, `assist_flash` |
| Placement | `headshot` |
| Technique | `noscope`, `wallbang`, `through_smoke`, `blind_kill`, `long_distance` |
| Weapon class | `knife_kill`, `taser_kill`, `grenade_kill`, `inferno_kill`, `impact_kill` |
| Penalties | `suicide`, `team_kill`, `team_assist` |
| Bomb | `bomb_plant`, `bomb_defuse`, `bomb_defuse_others`, `bomb_exploded`, `bomb_pickup`, `bomb_drop` |
| Hostage | `hostage_rescue`, `hostage_rescue_all`, `hostage_hurt`, `hostage_kill` |
| Objectives | `round_win`, `round_lose`, `mvp`, `match_win`, `match_lose` |
| Killstreaks | `streak.double` … `streak.godlike` |

---

## Killstreak tiers

| Kills | Key |
|-------|-----|
| 2 | `streak.double` |
| 3 | `streak.triple` |
| 4 | `streak.domination` |
| 5 | `streak.rampage` |
| 6 | `streak.mega` |
| 7 | `streak.ownage` |
| 8 | `streak.ultra` |
| 9 | `streak.killing_spree` |
| 10 | `streak.monster` |
| 11 | `streak.unstoppable` |
| 12+ | `streak.godlike` |

Controlled by `Points.KillStreaksEnabled`, `Points.SecondsBetweenKills` and `Points.KillstreakResetOnRoundEnd`.

---

## Gates

Four settings in [`config.jsonc`](Configuration#rank) decide whether an award happens.

| Gate | Effect |
|------|--------|
| `Rank.MinPlayers` | Suppresses the award. The kill is still counted |
| `Rank.FfaMode` | Suppresses team-damage penalties. Kills still counted |
| `Rank.WarmupPoints` | `false` discards the whole death event — no stats, no killstreak, no module claim |
| `Rank.PointsForBots` | `false` discards the whole death event, same as above |

Round, match and bomb counters come from other events and are unaffected.

---

## Scaling

Applied in order, rounded once away from zero at the end:

1. **Dynamic scaling** — `Points.DynamicKillPoints` / `DynamicDeathPoints` scale by the rank gap, bounded by the `Min` / `Max` multipliers. Evenly matched players trade the configured value.
2. **VIP multiplier** — `Vip.Multiplier` for holders of a flag in `Vip.Flags`. Core's awards only; a module applies it itself if it wants it.

A VIP landing an evenly-matched long-range knife headshot at the defaults: `2 + 3 + 5 + 3 = 13`, × 1.0 dynamic, × 1.25 VIP = **16**.

---

## Chat output

| Setting | Effect |
|---------|--------|
| `Points.ShowPointMessages` | Server default |
| `Points.RoundEndSummary` | One message per round instead of one per action |
| `Points.ShowPlayerNames` | Name the counterparty |
| `Points.ShowRankChangeMessages` | Announce promotions and demotions |
| `!togglepointmsg` | Per-player override of the server default |

---

## Re-tuning

Values apply to the next event. Nothing recalculates history, so raising a value never back-pays and lowering one never claws back. Use `!resetrank` per player, or [Ranks_Prestige](Module-Prestige) for a visible restart that keeps the stored total.
