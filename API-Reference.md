# API Reference

Every member of `IRanksApi`. Key: `Ranks.Api.v1`. See [API Integration](API-Integration) for how to attach.

Every event is raised on the game thread. Handlers run inside core's pipeline — do not block and do not touch the database from one.

The API is additive-only after 1.0: a renamed or re-signed member is a `MissingMethodException` at call time, not a build error.

---

## Readiness

| Member | Description |
|--------|-------------|
| `bool IsCoreReady { get; }` | True once configuration is bound and the schema probe has run |
| `event Action CoreReady` | Fires once per load cycle |

Check `IsCoreReady` before subscribing to `CoreReady` — a module loading after core would subscribe to an event that already fired. `RanksModuleBase.Register()` does this for you.

---

## Player data

| Member | Description |
|--------|-------------|
| `bool IsLoaded(ulong steamId)` / `(IPlayer)` | Whether the record is resident |
| `int GetPoints(ulong steamId)` / `(IPlayer)` | Current points |
| `void SetPoints(ulong, int points, string reason)` / `(IPlayer, …)` | Set an absolute total |
| `void AddPoints(ulong, int amount, string reason, bool showMessage = true)` / `(IPlayer, …)` | Add or subtract |
| `RanksPlayerSnapshot? GetSnapshot(ulong)` / `(IPlayer)` | Immutable view, or null if not loaded |
| `string? GetDesiredClanTag(ulong steamId)` | The tag core would write, or null. Side-effect free |

`reason` is a stable key, never prose — it reaches the detail log and `PointsChanged`.

```csharp
public sealed record RanksPlayerSnapshot(
    ulong SteamId, string Name, int Points,
    string RankName, string RankTag, int RankIndex,
    long Kills, long Deaths, long Assists,
    long RoundWins, long RoundLosses,
    long MatchWins, long MatchLosses,
    long BombsPlanted, long BombsDefused,
    DateTime FirstSeen, DateTime LastSeen)
{
    public long Headshots { get; init; }
    public long Hits { get; init; }
    public long Misses { get; init; }
}
```

Carries no leaderboard position — that needs a query, through `GetPositionAsync`. Accuracy is `Hits / (Hits + Misses)`: one shotgun blast can land several hits, so there is no shot total.

`GetSnapshot` answers only for a loaded player; [`LoadSnapshotAsync`](#display-data) also reads one who is offline.

---

## Statistics

| Member | Description |
|--------|-------------|
| `long GetStat(ulong steamId, string statKey)` | One of core's fixed counters |

Valid keys: `points` or `core.points`, `core.kills`, `core.deaths`, `core.assists`, `core.headshots`, `core.hits`, `core.misses`, `core.round_wins`, `core.round_losses`, `core.match_wins`, `core.match_losses`, `core.bombs_planted`, `core.bombs_defused`.

Stat keys keep the `core.` prefix that point-event keys dropped. `kill` is a point event and returns `0` here — the counter is `core.kills`.

---

## Leaderboards

| Member | Description |
|--------|-------------|
| `Task<IReadOnlyList<RanksLeaderboardEntry>> GetTopAsync(string statKey = "points", int limit = 10)` | Top N by any valid stat key |
| `Task<int> GetPositionAsync(ulong steamId, string statKey = "points")` | 1-based position |
| `Task<int> GetTotalRankedAsync()` | How many players are ranked |

```csharp
public sealed record RanksLeaderboardEntry(
    int Position, ulong SteamId, string Name,
    long Value, string RankName, string RankTag);
```

These hit the database. Do not call them from an event handler.

---

## Events

| Event | Signature |
|-------|-----------|
| `PlayerDataLoaded` | `Action<RanksPlayerSnapshot>` |
| `PointsChanging` | `Action<RanksPointsChangingArgs>` |
| `PointsChanged` | `Action<RanksPointsChangedArgs>` |
| `RankChanged` | `Action<RanksRankChangedArgs>` |
| `PlayerDataSaved` | `Action<RanksPlayerSnapshot>` |
| `PlayersPurged` | `Action<IReadOnlyList<ulong>>` |
| `MaintenanceDue` | `Action` |

`PlayersPurged` carries the deleted SteamIDs so a module can sweep its own tables in the same pass. `MaintenanceDue` is core's quiet window, raised after core's own maintenance completes.

### `PointsChanging`

```csharp
public sealed class RanksPointsChangingArgs
{
    public required ulong   SteamId             { get; init; }
    public required string  EventKey            { get; init; }  // e.g. "death"
    public required ulong?  CounterpartySteamId { get; init; }  // attacker on a death, victim on a kill
    public required int     BaseAmount          { get; init; }  // before any multiplier

    public int  Amount { get; set; }
    public bool Cancel { get; set; }
}
```

Fires for core's own awards only, never for `AddPoints` or `SetPoints`. `Cancel = true` suppresses the write and `PointsChanged` does not fire.

Do not score here. Subscribers run in subscription order, each sees the previous one's `Amount`, and that order across modules is undefined.

### Settled events

```csharp
public sealed record RanksPointsChangedArgs(
    ulong SteamId, int OldPoints, int NewPoints, int Delta, string Reason);

public sealed record RanksRankChangedArgs(
    ulong SteamId, int Points,
    string OldRankName, string NewRankName,
    int OldRankIndex, int NewRankIndex,
    bool Promoted);
```

`RankChanged` fires on either direction; `Promoted` tells you which.

---

## Kill arbitration

| Member | Description |
|--------|-------------|
| `void SetKillArbiter(IRanksKillArbiter? arbiter)` | Registers the arbiter, or `null` to clear |

```csharp
public interface IRanksKillArbiter
{
    RanksKillClaim? ClaimKill(RanksKillContext context);
}

public sealed record RanksKillContext(
    ulong AttackerSteamId, ulong? VictimSteamId,
    bool VictimIsBot, bool FriendlyFire,
    string Weapon, float Distance, int HitGroup,
    IReadOnlySet<string> Attributes);

public sealed record RanksKillClaim(
    string Reason, int Points,
    string? DisplayText = null,
    bool SuppressCoreAwards = false);
```

Core asks before awarding. Return `null` to leave the kill to core. `Reason` is a stable key; `DisplayText` carries the words.

Runs on the game thread inside core's award path — return fast and do not touch the database. At most one arbiter is active; a second registration replaces the first.

`RanksKillAttributes` holds the flag vocabulary: `headshot`, `noscope`, `thrusmoke`, `attackerblind`, `attackerinair`, `assistedflash`, `penetrated`, `dominated`, `revenge`, `team_kill`. `RanksKillAttributes.All` is the full list.

---

## Gates and settings

| Member | Description |
|--------|-------------|
| `bool ArePointsEnabled { get; }` | Whether core is scoring |
| `RanksPointSettings GetPointSettings()` | Fresh snapshot per call, so it tracks live reloads |

```csharp
public sealed record RanksPointSettings(
    bool UseCoreRankingLogic, int MinPlayers,
    bool WarmupPoints, bool BotsEnabled, bool FfaMode,
    double VipMultiplier, IReadOnlyList<string> VipFlags,
    bool DynamicKillPoints,  double DynamicKillMin,  double DynamicKillMax,
    bool DynamicDeathPoints, double DynamicDeathMin, double DynamicDeathMax,
    int StartPoints, int MinPoints,
    IReadOnlyDictionary<string, int> EventValues);
```

Readable in both modes. With `UseCoreRankingLogic` off core applies none of these itself, so an absolute module reads them as the operator's intent and honours them.

---

## Database

| Member | Description |
|--------|-------------|
| `string ConnectionName { get; }` | The connection core is using |
| `string ResolveTableName(string baseName)` | Applies the operator's prefix and suffix |
| `void RegisterMigrations(Assembly assembly, string pluginId)` | Hands migrations to core's runner |

Call `RegisterMigrations` from the handshake, not `Load` — there is no API yet in `Load`. It dedupes on `(assembly, pluginId)`.

---

## Menu entries

| Member | Description |
|--------|-------------|
| `void RegisterMenuEntry(string moduleId, RanksMenuEntry entry)` | Adds one row to core's menu |
| `void UnregisterMenuEntries(string moduleId)` | Drops every row a module registered |

```csharp
public sealed record RanksMenuEntry
{
    public required string Section { get; init; }          // RanksMenuSections.*
    public required string Label { get; init; }            // already localized
    public required Func<IPlayer, IMenu?> Build { get; init; }
    public int Order { get; init; }                        // ascending; core's own sit at 0
}

public static class RanksMenuSections
{
    public const string Statistics = "statistics";
    public const string Settings   = "settings";
    public const string Root       = "root";               // use sparingly
}
```

Core calls `Build` when the player opens the parent and nests what it returns, so the module owns its own layout and paging. Returning `null` greys the row out.

| Rule | Why |
|------|-----|
| `Build` runs on the **game thread** and must not block | Load inside a `PagedCollectionComponent`, as core's leaderboard does |
| Entries are keyed on `(moduleId, Section, Label)` | The handshake re-runs on every load, so re-registering replaces rather than duplicates |
| A throwing `Build` is one greyed row | Core guards the call and logs the module id |
| `RanksModuleBase.Unregister` drops them for you | An entry outliving its module is a delegate into an unloaded assembly |

An unrecognised `Section` is dropped rather than guessed at.

---

## Display overrides

| Member | Description |
|--------|-------------|
| `void SetDisplayOverride(IPlayer player, RanksDisplayOverride overlay)` | Overlay what the scoreboard shows |
| `void ClearDisplayOverride(IPlayer player)` | Remove it |
| `RanksDisplayOverride? GetDisplayOverride(IPlayer player)` | Read the current one |

```csharp
public sealed record RanksDisplayOverride(
    int?    Points    = null,   // display total; the tier is resolved from this
    string? RankMode  = null,   // one of RanksDisplayModes
    string? TagPrefix = null);  // prepended to the tier's clan tag

public static class RanksDisplayModes
{
    public const string Off = "Off";
    public const string Premier = "Premier";
    public const string Competitive = "Competitive";
    public const string Wingman = "Wingman";
    public const string Custom = "Custom";
}
```

Each field is optional; `null` keeps core's answer. An unparseable `RankMode` falls back to core's mode. Core resolves the rank icon, its mode, the clan tag and the synced score from the overlay, so a module never writes those fields itself.

Session-scoped and never persisted. Re-apply from `PlayerDataLoaded` to survive a reconnect.

---

## Persistence

| Member | Description |
|--------|-------------|
| `Task<bool> SavePlayerAsync(ulong steamId)` | False when the SteamID is not tracked |
| `Task<int> SaveAllAsync()` | Returns records committed. Coalesces with an in-flight pass |

Core already saves on its interval, on disconnect, on map change and at round end.

---

## Display data

Read-only figures for a plugin that draws Ranks' pages itself, such as a custom menu renderer, so what it shows matches core's menus and the scoreboard.

| Member | Description |
|--------|-------------|
| `IReadOnlyList<RanksTier> GetLadder()` | The rank ladder, lowest tier first. A fresh list per call, so it tracks live reloads |
| `RanksRankIcon GetRankIcon(int points)` | What the scoreboard draws for a point total in the configured `Scoreboard.RankMode` |
| `Task<RanksPlayerSnapshot?> LoadSnapshotAsync(ulong steamId)` | Any player's snapshot, connected or not. Null when the player has never been seen or the read fails |

```csharp
public sealed record RanksTier(int Index, string Name, string Tag, int Points, string Hex);

public sealed record RanksRankIcon(string Mode, int Value);
```

`Index` is 0-based, the same index as `RanksPlayerSnapshot.RankIndex`. `Points` is the tier's threshold and `Hex` its menu colour, both from `ranks.jsonc`.

`Mode` is one of `RanksDisplayModes`. `Value` is what core writes to the scoreboard: the point total in `Premier`, the icon index in `Competitive`, `Wingman` and `Custom`, and `0` when `Off`. It comes from the scoreboard's own calculation, but for a number rather than a player, so a display override does not apply.

`LoadSnapshotAsync` returns the resident record when the player is loaded, since the stored row lags anything earned after the last save. Otherwise it reads the database, and the task completes off the game thread.
