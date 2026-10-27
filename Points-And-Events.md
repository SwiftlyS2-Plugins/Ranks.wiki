# Points and Events

`points.jsonc` prices every action core recognises. 44 entries: 33 named events and 11 killstreak tiers.

Attribute awards stack on the base kill. A knife headshot pays `core.kill` + `core.headshot` + `core.knife_kill` = 10 at the defaults.

Setting a value to `0` disables the award and its chat message, not the stat counter. Negative values are penalties, floored by `Rank.MinPoints`.

---

## Default file

```jsonc
{
  "Points": {
    "Values": {
      "core.kill": 2,
      "core.death": -3,
      "core.assist": 1,
      "core.assist_flash": 1,
      "core.headshot": 3,
      "core.suicide": 0,
      "core.team_kill": 0,
      "core.team_assist": 0,
      "core.noscope": 5,
      "core.wallbang": 4,
      "core.through_smoke": 3,
      "core.blind_kill": 3,
      "core.long_distance": 3,
      "core.knife_kill": 5,
      "core.taser_kill": 5,
      "core.grenade_kill": 5,
      "core.inferno_kill": 5,
      "core.impact_kill": 5,
      "core.bomb_plant": 10,
      "core.bomb_defuse": 10,
      "core.bomb_defuse_others": 10,
      "core.bomb_exploded": 10,
      "core.bomb_pickup": 2,
      "core.bomb_drop": -2,
      "core.hostage_rescue": 10,
      "core.hostage_rescue_all": 10,
      "core.hostage_hurt": 0,
      "core.hostage_kill": -20,
      "core.round_win": 2,
      "core.round_lose": -2,
      "core.mvp": 10,
      "core.match_win": 15,
      "core.match_lose": -5,

      "core.streak_double": 5,
      "core.streak_triple": 6,
      "core.streak_domination": 7,
      "core.streak_rampage": 8,
      "core.streak_mega": 9,
      "core.streak_ownage": 10,
      "core.streak_ultra": 11,
      "core.streak_killing_spree": 12,
      "core.streak_monster": 13,
      "core.streak_unstoppable": 14,
      "core.streak_godlike": 15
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
| Killstreaks | `streak_double` … `streak_godlike` |

---

## Killstreak tiers

| Kills | Key |
|-------|-----|
| 2 | `core.streak_double` |
| 3 | `core.streak_triple` |
| 4 | `core.streak_domination` |
| 5 | `core.streak_rampage` |
| 6 | `core.streak_mega` |
| 7 | `core.streak_ownage` |
| 8 | `core.streak_ultra` |
| 9 | `core.streak_killing_spree` |
| 10 | `core.streak_monster` |
| 11 | `core.streak_unstoppable` |
| 12+ | `core.streak_godlike` |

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
