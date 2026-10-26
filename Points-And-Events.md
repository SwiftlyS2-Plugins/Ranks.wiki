# Points and Events

`points.jsonc` prices every action core recognises. One entry per event, 44 in total.

---

## Default file

<details open>
<summary>Default <code>points.jsonc</code></summary>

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

      // Killstreak tiers: 2 kills through 12-or-more, all in one round.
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

</details>

---

## The catalogue stacks

Attribute awards are **added on top** of the base kill, not chosen between. A knife headshot pays
`core.kill` + `core.headshot` + `core.knife_kill` — 2 + 3 + 5 = **10** at the defaults.

That is deliberate: it keeps each value independently meaningful. Pricing a *combination* as its
own thing is [Ranks_CustomCombos](Module-CustomCombos)' job.

| Group | Events |
|-------|--------|
| **Base** | `kill`, `death`, `assist`, `assist_flash` |
| **Placement** | `headshot` |
| **Technique** | `noscope`, `wallbang`, `through_smoke`, `blind_kill`, `long_distance` |
| **Weapon class** | `knife_kill`, `taser_kill`, `grenade_kill`, `inferno_kill`, `impact_kill` |
| **Penalties** | `suicide`, `team_kill`, `team_assist` |
| **Bomb** | `bomb_plant`, `bomb_defuse`, `bomb_defuse_others`, `bomb_exploded`, `bomb_pickup`, `bomb_drop` |
| **Hostage** | `hostage_rescue`, `hostage_rescue_all`, `hostage_hurt`, `hostage_kill` |
| **Objectives** | `round_win`, `round_lose`, `mvp`, `match_win`, `match_lose` |
| **Killstreaks** | eleven tiers, `streak_double` through `streak_godlike` |

### Killstreak tiers

Eleven tiers covering 2 through 12-or-more kills in one round. A streak past the top tier keeps
paying the top tier, so a long run keeps rewarding rather than falling off.

A streak is a property of the **round**, not of any single kill — which is why a streak restricted
to one weapon or placement is a combo and belongs to a module.

---

## Setting a value to `0`

`0` disables the event's **award and its chat line** — but **not** its stat counter.

That is the rule across the whole plugin: **points are a judgement, counters are facts.** A server
that does not pay for bomb plants still counts them, so `!stats` and the API stay truthful.

The defaults already ship three events at `0` — `suicide`, `team_kill`, `team_assist` — where the
penalty is debatable and the counter is not.

---

## Negative values

A negative value is a penalty. `core.death` is `-3`, `core.hostage_kill` is `-20`.

`Rank.MinPoints` (default `0`) is the floor a player cannot fall below, so penalties cannot drive
someone into a negative rank.

---

## Gates

Five settings in [`config.jsonc`](Configuration#rank) decide whether an award happens at all.
**They do not all behave the same way**, and the difference matters.

| Gate | Setting | Effect |
|------|---------|--------|
| Minimum players | `Rank.MinPlayers` | Suppresses the **award**; the kill is still counted |
| FFA mode | `Rank.FfaMode` | Suppresses team-damage penalties; kills still counted |
| Warmup | `Rank.WarmupPoints` | **Discards the death event entirely** |
| Bot involved | `Rank.PointsForBots` | **Discards the death event entirely** |

### Why warmup and bots are different

`MinPlayers` and `FfaMode` are judgements about when play is worth *paying* for — the kills still
happened, between real players, so they are still facts.

Warmup and bot involvement are not judgements about value. They ask whether this was play at all. A
warmup round is not the match, and a bot is not a player. With either gate off, the matching
`player_death` is dropped before anything derives from it: **no `kills`, `deaths` or `assists`, no
killstreak, and no module claim.**

> [!WARNING]
> **This is why a killstreak cannot be farmed against bots.** A streak belongs to the round rather
> than to one kill, so there is no counterparty for a per-award gate to inspect — only dropping the
> whole event works. Suppressing just the award left `core.streak_godlike` (15 points) payable
> against AI on any server that left bots in.

Round, match and bomb counters come from other events and are unaffected — a warmup round that ends
still moves the round counters.

---

## Scaling

Two multipliers apply to core's own awards, in this order.

### 1. Dynamic scaling

With `Points.DynamicKillPoints` on, a kill is scaled by the rank gap between the two players:
beating someone far above you pays more, farming someone far below pays less. Two evenly matched
players trade exactly the configured value.

Bounded by `DynamicKillMin` (0.5) and `DynamicKillMax` (3.0) — **multipliers**, not point values.
Deaths scale the same way under `DynamicDeathPoints`.

### 2. VIP multiplier

`Vip.Multiplier` (1.25) applies to every core award for holders of a flag in `Vip.Flags`.

It applies to **core's awards only**. A module that wants to honour VIP applies it itself.

### Rounding

The result is rounded once, away from zero, at the end. A kill worth 2 that scales to 2.4 pays 3,
not 2 — and a death penalty never rounds to a free death.

---

## Chat output

| Setting | Effect |
|---------|--------|
| `Points.ShowPointMessages` | Server-wide default for point lines |
| `Points.RoundEndSummary` | Batch lines into one message per round |
| `Points.ShowPlayerNames` | Name the counterparty |
| `Points.ShowRankChangeMessages` | Announce promotions and demotions |
| `!togglepointmsg` | The player's own override of the server default |

On a busy server `RoundEndSummary: true` is usually right — one line per round instead of one per
kill.

---

## Worked example

Defaults, a VIP killing an evenly matched opponent with a knife headshot at range:

| Step | Value |
|------|-------|
| `core.kill` | 2 |
| `core.headshot` | +3 |
| `core.knife_kill` | +5 |
| `core.long_distance` (if ≥ 2000 units) | +3 |
| Subtotal | **13** |
| Dynamic scaling (evenly matched → 1.0×) | 13 |
| VIP multiplier (1.25×) | 16.25 |
| Rounded away from zero | **16** |

---

## Re-tuning a live server

Point values reload on save and apply to the **next** event. Nothing recalculates history — a
player's total is the sum of what was awarded at the time.

That makes raising values safe and lowering them cosmetic: existing totals keep whatever they were
worth. If you need a reset, that is `!resetrank` per player, or
[Ranks_Prestige](Module-Prestige) for a visible restart that keeps the real total.

---

## Next steps

- [Rank Ladder](Rank-Ladder) — turn points into tiers
- [Configuration](Configuration#points) — the scaling and chat settings
- [Module-CustomCombos](Module-CustomCombos) — price combinations rather than single attributes
