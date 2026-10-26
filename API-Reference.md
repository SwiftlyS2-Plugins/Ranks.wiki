# API Reference

Every member of `IRanksApi`, the shared interface modules bind against.

> [!NOTE]
> **Shared-interface key:** `Ranks.Api.v1`
>
> For how to attach, see [API Integration](API-Integration).

> [!CAUTION]
> **Every event below is raised on the game thread, and that is part of the contract.** Handlers run
> inside core's own pipeline. Do not block, and do not touch the database from one — hand work to a
> background task if you need it.

---

## Readiness

| Member | Description |
|--------|-------------|
| `bool IsCoreReady { get; }` | True once configuration is bound and the schema probe has run |
| `event Action CoreReady` | Fires once per load cycle |

> [!WARNING]
> **Check `IsCoreReady` before subscribing to `CoreReady`.** A module that loads *after* core would
> otherwise subscribe to an event that has already fired and wait forever.
>
> `RanksModuleBase` handles this for you.

---

## Player data

| Member | Description |
|--------|-------------|
| `bool IsLoaded(ulong steamId)` / `(IPlayer)` | Whether the record is resident |
| `int GetPoints(ulong steamId)` / `(IPlayer)` | Current points |
| `void SetPoints(ulong, int points, string reason)` / `(IPlayer, …)` | Set an absolute total |
| `void AddPoints(ulong, int amount, string reason, bool showMessage = true)` / `(IPlayer, …)` | Add or subtract |
| `RanksPlayerSnapshot? GetSnapshot(ulong)` / `(IPlayer)` | An immutable view, or null if not loaded |
| `string? GetDesiredClanTag(ulong steamId)` | The tag core would write, or null |

`reason` is a **stable key, never prose** — it is written to the detail log and carried on
`PointsChanged`, so translated text would make a module-facing identity change with the server's
language. Use something like `"mymodule.objective"`.

`showMessage: false` suppresses the chat line, for a module that prints its own.

`GetDesiredClanTag` is read-only and side-effect free, so a tag arbiter can ask without fighting
core.

> [!NOTE]
> **`GetSnapshot` carries no leaderboard position.** Everything on it is already resident, so
> building one is allocation-only — whereas "47th of 3812" needs a query. That is
> `GetPositionAsync`.

### `RanksPlayerSnapshot`

```csharp
public sealed record RanksPlayerSnapshot(
    ulong SteamId, string Name, int Points,
    string RankName, string RankTag, int RankIndex,
    long Kills, long Deaths, long Assists,
    long RoundWins, long RoundLosses,
    long MatchWins, long MatchLosses,
    long BombsPlanted, long BombsDefused,
    DateTime FirstSeen, DateTime LastSeen);
```

---

## Statistics

| Member | Description |
|--------|-------------|
| `long GetStat(ulong steamId, string statKey)` | One of core's fixed counters |

Valid keys:

| Key | |
|-----|---|
| `points` *or* `core.points` | the ladder total |
| `core.kills` · `core.deaths` · `core.assists` | |
| `core.round_wins` · `core.round_losses` | |
| `core.match_wins` · `core.match_losses` | |
| `core.bombs_planted` · `core.bombs_defused` | |

> [!WARNING]
> **Stat keys are plural; point-event keys are singular.** `core.kill` is a *point event* and is not
> a valid stat key — it returns `0` forever rather than throwing. The counter is `core.kills`.

Read-only by design: core is the single writer for its own counters.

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

`PlayersPurged` carries the deleted SteamIDs so a module can sweep its own tables in the same pass.
`MaintenanceDue` is core's quiet window, raised after core's own maintenance completes — do heavy
work there rather than on a timer of your own.

### `PointsChanging` — the cancellable one

```csharp
public sealed class RanksPointsChangingArgs
{
    public required ulong   SteamId             { get; init; }
    public required string  EventKey            { get; init; }  // e.g. "core.death"
    public required ulong?  CounterpartySteamId { get; init; }  // attacker on a death, victim on a kill
    public required int     BaseAmount          { get; init; }  // before any multiplier

    public int  Amount { get; set; }   // mutable
    public bool Cancel { get; set; }   // suppresses the write entirely
}
```

A **class**, not a record struct, because subscribers mutate it — a struct would be copied per
subscriber and every change discarded.

> [!WARNING]
> **Fires for core's own awards only — never for `AddPoints` or `SetPoints`.** A module cannot veto
> another module's deliberate write, and an interception loop is impossible by construction.

> [!CAUTION]
> **Do not score from `PointsChanging`.** Subscribers run in subscription order and each sees the
> previous one's `Amount`, and that order across modules is **undefined**. Two modules scaling the
> same award produce a different result depending on load order. Call `AddPoints` with your own
> number instead.

`Cancel = true` suppresses the write, and `PointsChanged` does not then fire.

### The settled events

```csharp
public sealed record RanksPointsChangedArgs(
    ulong SteamId, int OldPoints, int NewPoints, int Delta, string Reason);

public sealed record RanksRankChangedArgs(
    ulong SteamId, int Points,
    string OldRankName, string NewRankName,
    int OldRankIndex, int NewRankIndex,
    bool Promoted);
```

`RankChanged` fires on **either** direction; `Promoted` tells you which.

---

## Kill arbitration

| Member | Description |
|--------|-------------|
| `void SetKillArbiter(IRanksKillArbiter? arbiter)` | Registers the arbiter, or `null` to clear |

Core consults the arbiter **before** awarding a kill. That ordering is the only one under which
suppression is expressible — a module hooking `player_death` itself cannot stop core, and plugin
order is not guaranteed.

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

Return `null` to leave the kill entirely to core.

Flag-shaped facts arrive in `Attributes`; valued ones stay as fields, because an arbiter matching
"past 2000 units" or "hitgroup 5" needs the number and core cannot pre-expand a set entry for every
threshold somebody might configure.

`Reason` is a stable key; `DisplayText` carries the words.

> [!CAUTION]
> **`ClaimKill` runs on the game thread inside core's award path.** Returning fast matters; touching
> the database there does not.

> [!WARNING]
> **At most one arbiter is active.** A second registration replaces the first — the same
> single-authority constraint as absolute scoring. Core does not police an operator pairing one with
> a rating module.

### `RanksKillAttributes`

The flag vocabulary, shared so core and an arbiter cannot disagree by a typo:

`headshot` · `noscope` · `thrusmoke` · `attackerblind` · `attackerinair` · `assistedflash` ·
`penetrated` · `dominated` · `revenge` · `team_kill`

`RanksKillAttributes.All` is the full list, for validating configured names at load.

---

## Gates and settings

| Member | Description |
|--------|-------------|
| `bool ArePointsEnabled { get; }` | Whether core is scoring (`Rank.UseCoreRankingLogic`) |
| `RanksPointSettings GetPointSettings()` | A fresh snapshot per call, so it tracks live reloads |

```csharp
public sealed record RanksPointSettings(
    bool UseCoreRankingLogic, int MinPlayers,
    bool WarmupPoints, bool PointsForBots, bool FfaMode,
    double VipMultiplier, IReadOnlyList<string> VipFlags,
    bool DynamicKillPoints,  double DynamicKillMin,  double DynamicKillMax,
    bool DynamicDeathPoints, double DynamicDeathMin, double DynamicDeathMax,
    int StartPoints, int MinPoints,
    IReadOnlyDictionary<string, int> EventValues);
```

> [!NOTE]
> **Readable in both modes.** With `UseCoreRankingLogic` off core applies none of these itself — a
> rating module reads them as *the operator's stated intent* rather than as core's behaviour. That
> is how [Ranks_EloPoints](Module-EloPoints) honours `MinPlayers` and `StartPoints` without asking
> the operator to configure them twice.

---

## Database coordination

| Member | Description |
|--------|-------------|
| `string ConnectionName { get; }` | The connection core is using |
| `string ResolveTableName(string baseName)` | Applies the operator's prefix and suffix |
| `void RegisterMigrations(Assembly assembly, string pluginId)` | Hands migrations to core's runner |

> [!WARNING]
> **Call `RegisterMigrations` from the handshake, not from `Load`** — there is no API yet in `Load`.
> It is idempotent: core dedupes on `(assembly, pluginId)` and migrates each exactly once per
> process.

See [API Integration](API-Integration#5-migrations).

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
    public const string DangerZone = "DangerZone";
    public const string Custom = "Custom";
}
```

Every field is optional and independently overridable; a `null` field keeps core's own answer. An
unparseable `RankMode` falls back to core's mode rather than blanking the scoreboard.

> [!NOTE]
> **Every display surface core owns is resolved from the overlay** — the rank icon, the mode it is
> drawn in, the clan tag and the synced score. Deduct from `Points` and the tier, icon and tag all
> follow together. A module never has to write those fields itself and never fights core for the
> tag.

> [!WARNING]
> **Session-scoped and never persisted.** The overlay is dropped when the player disconnects. A
> module that wants it to survive a reconnect re-applies it from `PlayerDataLoaded`.

`RanksDisplayModes` is a set of strings rather than an enum because the enum lives in core's own
assembly, which a module does not reference. Core parses them by name, so they must match exactly.

[Ranks_Prestige](Module-Prestige) is the reference implementation.

---

## Explicit persistence

| Member | Description |
|--------|-------------|
| `Task<bool> SavePlayerAsync(ulong steamId)` | False when the SteamID is not tracked |
| `Task<int> SaveAllAsync()` | Returns records committed |

`SaveAllAsync` coalesces — a concurrent call joins the in-flight pass rather than starting a second
one.

Core already saves on its interval, on disconnect, on map change and at round end. Reach for these
only when you need a specific point in time, such as just before your own heavy write.

---

## Versioning

> [!CAUTION]
> **Additive only after 1.0.** There is no package registry and therefore no version negotiation, so
> a renamed or re-signed member is a `MissingMethodException` at call time rather than a build error
> anyone sees.

---

## Next steps

- [API Integration](API-Integration) — attach, subscribe, migrate
- [Modules](Modules) — what a module may and may not do
