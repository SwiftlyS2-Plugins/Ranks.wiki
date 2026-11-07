# Ranks_EloPoints

Faceit-style Elo rating. Rating moves on match outcome relative to expectation, not on kills.

**Kind: absolute** — it is the sole scoring authority while installed. Tables: `ranks_elopoints` (current season), `ranks_elopoints_history` (finished seasons). Requires Ranks 1.1.0 or newer.

Built for competitive 5v5. On FFA, deathmatch, arenas or surf it produces meaningless numbers.

---

## Setup

1. Set `Rank.UseCoreRankingLogic` to `false` in **core's** `config.jsonc`.
2. Drop the module in alongside `Ranks`.
3. Start the server once.
4. Copy this module's `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc`. Core's default rank ladder is built for accumulating points and puts everyone in the bottom tier.

Leaving `UseCoreRankingLogic` on makes core award per kill while this module overwrites the same value with a rating. The module warns once at startup.

Registers no commands — the rounded rating is written into core's `points`, so `!rank`, `!top`, the scoreboard and the clan tag already show it. Core's `!resetrank` and `!resetmyrank` clear the rating too.

---

## Configuration

`addons/swiftlys2/plugins/Ranks_EloPoints/config.jsonc`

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

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Rating.Mode` | string | `"RoundAccumulation"` | `RoundAccumulation` scores every round and averages; `Classic` scores the match result once |
| `Rating.K` | int | `50` | Maximum swing between evenly matched teams — 50 gives ±25 on a clean result |
| `Rating.PerformanceBonus` | int | `10` | Maximum swing from individual performance. `0` = result alone |
| `Rating.ConfidenceRounds` | int | `10` | Rounds of evidence a result is worth before it is believed in full. `0` disables shrinkage |
| `Rating.ExpectedRounds` | int | `24` | Fallback match length when `mp_maxrounds` cannot be read |
| `Abandon.Penalty` | int | `25` | Deducted when a player leaves and never returns. `0` disables |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

Read from core instead of configured here: `Rank.StartPoints`, `Rank.MinPoints`, `Rank.MinPlayers`, `Rank.WarmupPoints`, `Rank.BotsEnabled`, and `Database.VirtualPurgeMode` / `VirtualPurgeDays` for the season length.

---

## Modes

`RoundAccumulation` scores each round against the expectation at that moment, then averages across the match, so a player who joins at round 18 is rated on the four rounds they played. `Classic` is one win/draw/loss against one expectation, scaled by how much of the match the player was present for.

---

## Tuning

`K` sets the ceiling; `ConfidenceRounds` decides how much of it a given result earns. A 13-0 stomp between even teams is worth `+25` unshrunk, `+14.1` at `ConfidenceRounds = 10`.

If ratings feel sluggish, raise `K` before lowering `ConfidenceRounds`.

---

## Abandon penalty

A player who disconnects, **or moves to the spectator team**, and is still absent at match end takes `Abandon.Penalty` on top of the match result. Returning before match end clears it.

Consequences worth knowing:

- AFK managers that move idle players to spectator trigger it.
- A late filler who joins at round 17 and leaves at 19 earns about `+0.4` and loses 25. Set the penalty to `0` if that matters more than deterring quitters.
- The threshold that always deters is `K × E`. The shipped `25` is `K / 2`, which fully covers balanced matches; a quitter can still beat it on a lopsided one by leaving early.

`docs/verify-figures.ps1` in the repo reproduces the full table for any values.

---

## Seasons and resets

Seasons are core's — set `Database.VirtualPurgeMode` to `1` (monthly) or `Database.VirtualPurgeDays` in core's `config.jsonc`. The module has no season setting of its own.

- **When a season ends, every rating restarts.** Core puts everyone back on `Rank.StartPoints`, and each player's next match is rated from there.
- **Past seasons are kept.** A player's final rating moves to `ranks_elopoints_history` at the boundary if they are online, or the next time they join; until then it stays in `ranks_elopoints` with that season's `period`. Filter on `period` when reading the table directly.
- **A match in progress when a season ends goes unrated.** The next one is rated normally.
- **`!resetrank` and `!resetmyrank` clear the rating** for the current season; past seasons stay. A player reset mid-match is rated only on the rounds after the reset.

With seasons off (`Database.VirtualPurgeMode` `0` and `VirtualPurgeDays` `0`) ratings never restart — but a reset still sticks.

On first boot the module adds a `period` column to `ranks_elopoints` and creates `ranks_elopoints_history`. Existing ratings land on period `0` ("before seasons") and carry on unchanged.

---

## API

Publishes `Ranks.EloPoints.Api.v1`. `Ranks_EloPoints.Contract.dll` ships in this module's release zip twice — under `resources/exports/`, the copy every other plugin binds to, and beside `Ranks_EloPoints.dll`, so the module still loads when it is installed on an already-running server. Reference it with `Private="false"`.

```csharp
public interface IEloPointsApi
{
    const string InterfaceKey = "Ranks.EloPoints.Api.v1";
    const long AllTime = -1;

    Task<EloStanding?> GetStandingAsync(ulong steamId);
    Task<EloStanding?> GetStandingAsync(ulong steamId, long period);
    Task<IReadOnlyList<EloStanding>> GetTopAsync(int limit = 10);
    Task<IReadOnlyList<EloStanding>> GetTopAsync(int limit, long period);
    bool IsInRatedMatch(ulong steamId);
}
```

`Rating` is fractional and authoritative; core's `points` holds the rounded form, so the two legitimately differ by up to half a point. `GetStandingAsync` returns the last **settled** rating throughout a match.

The calls without a `period` answer for the current season only. Pass a period id from core's `IRanksApi.CurrentPeriod` or `GetPeriodsAsync()` for a past season's final ratings. `AllTime` answers `null` / an empty list: a rating is a level, not a running total, so there is nothing to add up across seasons.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Warning "this Ranks version has no seasons" | Ranks is older than 1.1.0 | Update Ranks; until then ratings never restart and resets do not clear them |
| Warning about `UseCoreRankingLogic` | Core is still scoring | Set it `false` in core's config |
| Everyone sits in the bottom tier | Core's point-shaped rank ladder is still in use | Copy `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc` |
| Everyone's rating dropped to the start value | A new season started | Expected — last season's final ratings are kept |
| One match was not rated | It was in progress when a season ended | Expected — the next match is rated normally |
| Ratings barely move | `ConfidenceRounds` shrinking short sessions | Raise `K` first |
| No match is ever rated | Fewer humans than `Rank.MinPlayers`, or no match end | Check core's `MinPlayers` and the match config |
| AFK players losing rating | AFK manager moves them to spectator | Lower or disable `Abandon.Penalty` |
| Numbers look meaningless | Running on FFA, DM, arenas or surf | Unsupported — 5v5 only |
