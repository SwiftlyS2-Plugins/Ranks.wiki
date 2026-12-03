# Ranks_EloPoints

Elo rating instead of per-kill points: the rating moves on match results against what was expected. **Kind: absolute.** Requires Ranks 1.1.0+.

For competitive 5v5 only — on FFA, deathmatch, arenas or surf the numbers mean nothing.

---

## Setup

1. Unzip the module next to Ranks and start the server once.
2. Copy the module's `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc`.

Core stops awarding its own points while the module runs, whatever `Rank.UseCoreRankingLogic` says. On Ranks older than 1.5.0, set it to `false` in **core's** `config.jsonc` yourself.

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

## Admin commands

Core's [admin commands](Commands#admin-commands) change the rating as well as the points.

| Command | Rating |
|---------|--------|
| `!setpoints` | Becomes the new total |
| `!givepoints` | Goes up by the points given |
| `!removepoints` | Goes down by the points taken, never below `Rank.MinPoints` |

The change counts as no match played. Points any other plugin gives or sets are replaced by the rating at the player's next match end or join. `!setpoints` to the total the player already shows still sets the rating to it (Ranks 1.5.0+), which makes such points stick.

---

## Seasons

Each new season restarts every rating at `Rank.StartPoints`. Past seasons' final ratings are kept in `ranks_elopoints_history`. A match running when a season ends is not rated.

| Action | Clears |
|--------|--------|
| `!resetrank`, `!resetmyrank`, Settings → Reset my rank | The player's rating for this season. Past seasons stay |
| [Purge](Database#purging) (`Database.PurgeDays`) | Every rating the player has |

A reset or purge that fails is retried with the next save. One the database refuses three times is dropped, with an error in the log. Connection failures, deadlocks, lock waits and timeouts the database driver reports as transient never count toward the three.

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
- A player has a standing in a season only once they finish a match in it. An [admin command](#admin-commands) alone doesn't give them one.
- `AllTime` returns `null` or an empty list — ratings don't add up across seasons.
- `Rating` is exact; core's `points` holds it rounded.
- During a match, `GetStandingAsync` returns the rating as last settled, or as an admin command changed it since.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Warning "this Ranks version has no seasons" | Ranks older than 1.1.0 | Update Ranks |
| Warning "core's Rank.UseCoreRankingLogic is true" | Ranks older than 1.5.0, still scoring per kill | Set it `false` in core's config, or update Ranks |
| Ranks warns "Ranks_EloPoints has claimed scoring" | `Rank.UseCoreRankingLogic` is `true` | Expected — core awards nothing while EloPoints runs. Set it `false` to silence the warning |
| Error "already owns scoring" | A second absolute module is installed | Remove one |
| Error "gave up resetting" or "gave up deleting" | The database refused the delete three times, for example without `DELETE` permission | Grant `DELETE`, then reset the player again. A purged player's rows stay until deleted by hand |
| A plugin's points are gone after a match or a rejoin | Only core's admin commands are taken into a rating | Expected — see [Admin commands](#admin-commands) |
| Everyone sits in the bottom rank | Core's default ladder is still in use | Copy `resources/examples/ranks-elo.jsonc` over core's `ranks.jsonc` |
| Everyone's rating dropped to the start value | A new season started | Expected — past ratings are kept |
| One match was not rated | It was running when a season ended, or when the module was reloaded | Expected — the next match is rated |
| Right after the module is first installed on a running server, the log shows `could not read the stored rating for` once per connected player | Its tables were still being created | Expected — a fresh install has no stored rating to read. See [Migrations](Database#migrations) |
| Ratings barely move | `ConfidenceRounds` damping short sessions | Raise `K` first |
| No match is ever rated | Fewer humans than `Rank.MinPlayers`, or no match end | Check core's `MinPlayers` and the match config |
| AFK players losing rating | AFK manager moves them to spectator | Lower or disable `Abandon.Penalty` |
| Numbers look meaningless | Not a 5v5 server | Unsupported |
