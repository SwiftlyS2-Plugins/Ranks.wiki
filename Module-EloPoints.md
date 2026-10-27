# Ranks_EloPoints

Faceit-style Elo rating. Rating moves on **match outcome relative to expectation**, not on kills.

**Kind: absolute** — while installed it is the sole scoring authority and core stops scoring. At
most one absolute module may be active at a time.

---

## Requirements

- `Ranks` core installed and loaded
- **`Rank.UseCoreRankingLogic` set to `false` in core's `config.jsonc`**
- A competitive match configuration (`mp_maxrounds`, halftime, win conditions)

> [!WARNING]
> **Leaving `UseCoreRankingLogic` on is the one misconfiguration that silently produces nonsense.**
> Core keeps awarding per kill while this module overwrites the same value with a rating, so the
> number means neither thing. The module warns once at startup when it sees that combination — it
> warns rather than overriding, because core's config is the operator's to set.

### Scope

**Built for competitive 5v5 and nothing else.** It assumes two teams, a round structure, and a
match that ends. On FFA, deathmatch, arenas or surf it will produce numbers, and those numbers will
be meaningless.

Matchmaking is the operator's job — this module rates the result, it does not decide who plays.

---

## Installation

1. Set `Rank.UseCoreRankingLogic` to `false` in **core's** `config.jsonc`.
2. Drop the module in alongside `Ranks`.
3. Start the server once.
4. **Replace core's ladder.** Copy this module's `resources/examples/ranks-elo.jsonc` over core's
   `ranks.jsonc` — a 10-band Faceit-style ladder. Core's default ladder is built for accumulating
   points and will put everyone in the bottom tier.

---

## Commands

**None.** The module writes the rounded rating into core's `points`, so `!rank`, `!top`, the
scoreboard and the clan tag already show it. An `!elo` would be a second way to read the same
number.

---

## Configuration

Config file: `addons/swiftlys2/plugins/Ranks_EloPoints/config.jsonc`

<details open>
<summary>Default <code>config.jsonc</code></summary>

```jsonc
{
  "EloPoints": {
    "Rating": {
      "Mode": "RoundAccumulation",
      "K": 50,
      "PerformanceBonus": 10,
      "ConfidenceRounds": 10,
      "ExpectedRounds": 24
    },
    "Abandon": {
      "Penalty": 25
    },
    "General": {
      "DetailedLogging": false
    }
  }
}
```

</details>

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Rating.Mode` | string | `"RoundAccumulation"` | `RoundAccumulation` scores every round and averages; `Classic` scores the match result once |
| `Rating.K` | int | `50` | Maximum swing between evenly matched teams — 50 gives ±25 on a clean result |
| `Rating.PerformanceBonus` | int | `10` | Maximum swing from individual performance; `0` = result alone |
| `Rating.ConfidenceRounds` | int | `10` | Rounds of evidence a result is worth before it is believed in full; `0` disables shrinkage |
| `Rating.ExpectedRounds` | int | `24` | Fallback match length when `mp_maxrounds` cannot be read |
| `Abandon.Penalty` | int | `25` | Deducted on top of the match result when a player leaves and never returns; `0` disables |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

### Read from core instead of configured here

Five settings already exist in core's config, and a rating module reads them rather than making you
set the same thing twice:

| Core setting | Used as |
|--------------|---------|
| `Rank.StartPoints` | The rating an unrated player enters their first match with |
| `Rank.MinPoints` | The floor a rating cannot fall below |
| `Rank.MinPlayers` | Minimum humans for a match to be rated at all |
| `Rank.WarmupPoints` | Whether warmup rounds count |
| `Rank.PointsForBots` | Whether a team with no rated humans can be rated |

Core applies none of these itself with `UseCoreRankingLogic` off. They are still the operator's
stated intent, and this module honours them.

---

## The two modes

**`RoundAccumulation` (default)** scores each round against the expectation at that moment, then
averages across the match. A player who joins at round 18 is rated on the four rounds they played,
not on a result they had almost no part in.

**`Classic`** is textbook Elo: one win/draw/loss against one expectation, scaled by how much of the
match the player was present for. Simpler, and much blunter about substitutes.

Both run through the same code path and the same clamps; they differ only in how the actual and
expected scores are produced.

---

## Tuning `K` and `ConfidenceRounds`

They pull in opposite directions and are easy to set contradictorily.

`K` sets the **ceiling**. `ConfidenceRounds` decides how much of that ceiling a given result
actually **earns** — a 13-0 stomp between even teams is worth `+25` unshrunk, but `+14.1` at the
shipped `ConfidenceRounds = 10`.

> [!NOTE]
> **If ratings feel sluggish, raise `K` before lowering `ConfidenceRounds`.** Lowering confidence
> makes short sessions swing as hard as full matches, which is the thing it exists to prevent.

---

## How it works

**During the match.** Each player gets a session the moment they join a live match, capturing the
counters they started from. Rounds are scored as they end. Joining late or leaving early changes how
much of the match a player is credited with, rather than excluding them.

**At match end.** Expected score comes from the two teams' average ratings. Actual score comes from
the result — per round and averaged in `RoundAccumulation`, once in `Classic`. The difference is
scaled by `K`, shrunk toward zero when the player saw fewer rounds than `ConfidenceRounds`,
adjusted by the performance bonus, then clamped and written.

```
Match Start → Session Capture → Round Scoring → Match End → Shrinkage → Bonus → Clamp → Write
```

---

## The abandon penalty

A player who disconnects, **or moves to the spectator team**, and is still absent when the match
ends takes `Abandon.Penalty` on top of whatever the match itself cost or paid them.

Coming back clears it — the penalty is decided at match end, not when they leave, so a reconnect
inside the same match is invisible to the rating.

Three consequences worth knowing before the first bug report:

- **Going to spectator counts as leaving.** Without that, the correct play when losing would be to
  spectate, and the ladder would be worthless.
- **AFK managers move idle players to spectator.** On a server running one, an AFK player is
  abandoning by this definition and will be penalised.
- **A late filler pays the same 25 as a full-match abandoner.** Someone who joins at round 17 and
  leaves at round 19 earns about `+0.4` and loses 25. Set `Abandon.Penalty` to `0` if that matters
  more on your server than deterring quitters.

### How large the penalty needs to be

Leaving early accrues almost no loss, so the penalty has to cover everything staying would still
have cost. The threshold that always deters is **`K × E`**.

The shipped `25` is `K / 2`, which fully covers **balanced** matches — `E = 0.5` caps the loss there
at 25. On a lopsided match a determined quitter can still beat it by leaving in the first third;
closing that needs roughly `K × 0.9` (`45` at the defaults), which is harsh on genuine disconnects
everywhere else.

`docs/verify-figures.ps1` in the repo reproduces the full table for whatever values you are
considering.

---

## For plugin developers

Publishes `Ranks.EloPoints.Api.v1`. `Ranks_EloPoints.Contract.dll` ships in this module's release
zip under `resources/exports/` — reference it with `Private="false"` and **do not copy it next to
your plugin**.

```csharp
public interface IEloPointsApi
{
    const string InterfaceKey = "Ranks.EloPoints.Api.v1";

    Task<EloStanding?> GetStandingAsync(ulong steamId);
    Task<IReadOnlyList<EloStanding>> GetTopAsync(int limit = 10);
    bool IsInRatedMatch(ulong steamId);
}
```

`Rating` is fractional and authoritative; core's `points` holds the rounded form for the ladder and
the scoreboard, so the two legitimately differ by up to half a point.

`IsInRatedMatch` reports that a match is running, not what it is currently worth — a match has no
result until it ends, and a provisional one would be treated as settled. `GetStandingAsync`
therefore returns the last **settled** rating throughout a match.

---

## Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Warning about `UseCoreRankingLogic` | Core is still scoring too | Set it to `false` in core's config |
| Everyone sits in the bottom tier | Core's point-shaped ladder is still in use | Copy `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc` |
| Ratings barely move | `ConfidenceRounds` shrinking short sessions | Raise `K` before lowering `ConfidenceRounds` |
| No match is ever rated | Fewer humans than `Rank.MinPlayers`, or no match end | Check core's `MinPlayers` and the match config |
| AFK players losing rating | AFK manager moves them to spectator | Lower or disable `Abandon.Penalty` |
| Numbers look meaningless | Running on FFA, DM, arenas or surf | Unsupported — this module is 5v5 only |

---

## Next steps

- [Modules](Modules) — absolute vs additive
- [Rank Ladder](Rank-Ladder) — why the ladder has to change
