# Ranks_EloPoints

Elo rating instead of per-kill points: the rating moves on match results against what was expected. **Kind: absolute.** Requires Ranks 1.1.0+.

For competitive 5v5 only — on FFA, deathmatch, arenas or surf the numbers mean nothing.

---

## Setup

1. Set `Rank.UseCoreRankingLogic` to `false` in **core's** `config.jsonc`.
2. Unzip the module next to Ranks and start the server once.
3. Copy the module's `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc`.

The rating is written into core's points, so `!rank`, `!top`, the scoreboard and clan tags show it. No commands of its own. `!resetrank` and `!resetmyrank` reset the rating too.

---

## Configuration

`addons/swiftlys2/configs/plugins/Ranks_EloPoints/config.jsonc`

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

| Setting | Default | Description |
|---------|---------|-------------|
| `Rating.Mode` | `"RoundAccumulation"` | `RoundAccumulation` rates every round and averages; `Classic` rates the match result once |
| `Rating.K` | `50` | Max swing between even teams; `50` = ±25. `1`–`200` |
| `Rating.PerformanceBonus` | `10` | Max extra swing from personal performance. `0` = result only. `0`–`100` |
| `Rating.ConfidenceRounds` | `10` | Rounds before a result counts in full. `0` = no damping. `0`–`100` |
| `Rating.ExpectedRounds` | `24` | Match length when `mp_maxrounds` can't be read. `1`–`200` |
| `Abandon.Penalty` | `25` | Lost for leaving a match for good. `0` = off. Keep at or above half of `K` |
| `General.DetailedLogging` | `false` | Extra console logging |

From core's config: `Rank.StartPoints`, `Rank.MinPoints`, `Rank.MinPlayers`, `Rank.WarmupPoints`, `Rank.BotsEnabled` and seasons.

Ratings move too slowly? Raise `K` before lowering `ConfidenceRounds`.

---

## Abandon penalty

Leaving — or moving to spectator — and still being away at match end costs `Abandon.Penalty` on top of the result. Returning before the end cancels it. AFK managers that move players to spectator trigger it.

---

## Seasons

Each new season restarts every rating at `Rank.StartPoints`. Past seasons' final ratings are kept in `ranks_elopoints_history`. A match running when a season ends is not rated.

---

## API

Publishes `Ranks.EloPoints.Api.v1`. Reference `resources/exports/Ranks_EloPoints.Contract.dll` from the release zip with `Private="false"`.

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

- Without `period`: the current season. With one: a past season's final ratings, by core's period id (`IRanksApi.CurrentPeriod`, `GetPeriodsAsync()`).
- `AllTime` returns `null` or an empty list — ratings don't add up across seasons.
- `Rating` is exact; core's `points` holds it rounded.
- During a match, `GetStandingAsync` returns the last settled rating.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Warning "this Ranks version has no seasons" | Ranks older than 1.1.0 | Update Ranks |
| Warning about `UseCoreRankingLogic` | Core is still scoring | Set it `false` in core's config |
| Everyone sits in the bottom rank | Core's default ladder is still in use | Copy `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc` |
| Everyone's rating dropped to the start value | A new season started | Expected — past ratings are kept |
| One match was not rated | It was running when a season ended | Expected |
| Ratings barely move | `ConfidenceRounds` damping short sessions | Raise `K` first |
| No match is ever rated | Fewer humans than `Rank.MinPlayers`, or no match end | Check core's `MinPlayers` and the match config |
| AFK players losing rating | AFK manager moves them to spectator | Lower or disable `Abandon.Penalty` |
| Numbers look meaningless | Not a 5v5 server | Unsupported |
