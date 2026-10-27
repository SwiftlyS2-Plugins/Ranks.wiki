# API Integration

How to build a plugin that attaches to Ranks.

The four official modules are the reference implementations — each is small enough to read in one
sitting, and `Ranks_Prestige` is the smallest.

---

## 1. Reference the contract

`Ranks.Contract.dll` ships inside the Ranks release zip, under `resources/exports/`. Reference it
**without copying it next to your plugin**:

```xml
<Reference Include="Ranks.Contract">
  <HintPath>path\to\Ranks.Contract.dll</HintPath>
  <Private>false</Private>
</Reference>
```

> [!WARNING]
> **`Private="false"` is not optional.** Two copies of the contract are two type identities for one
> interface, so the cross-plugin cast stops matching — with no build error anywhere.

---

## 2. Surviving without Ranks

Your plugin has to load on a server where Ranks is **not** installed. Three rules make that work:

1. Only **one file** in your plugin may name a `Ranks.Contract` type.
2. Every member of that file touching a contract type is
   `[MethodImpl(MethodImplOptions.NoInlining)]`.
3. Fields holding contract instances are typed `object?`. Everywhere else reads a plain
   `bool IsAvailable`.

> [!CAUTION]
> **Breaking any of the three takes the whole server down, not just your module.** A missing
> contract assembly fails while the CLR *prepares* the method that names it, so the throw lands in
> the **caller's** frame — a `try`/`catch` inside that method can never see it. Put the `try`/`catch`
> at the call site, as section 3 does.

---

## 3. Acquire the API

Not in `Load` — the shared interface does not exist yet there.

```csharp
public override void UseSharedInterface(IInterfaceManager im) => Acquire(im);
public override void OnSharedInterfaceInjected(IInterfaceManager im) => Acquire(im);

// The catch belongs here, not in the bridge: a missing Ranks.Contract.dll fails when the CLR
// JITs TryAcquire, which surfaces in this frame before the bridge's own catch can run.
private void Acquire(IInterfaceManager im)
{
    try
    {
        _bridge.TryAcquire(im);
    }
    catch (Exception ex)
    {
        _logger.LogDebug(ex, "MyModule: the Ranks contract could not be loaded.");
    }
}
```

Both overrides, because the handshake re-runs on every plugin load and unload. A module installed
without core must say so and do nothing — never fail the host.

> [!NOTE]
> **Report absence from `OnAllPluginsLoaded`, not from here.** This runs on every handshake rebuild
> and would repeat itself; `OnAllPluginsLoaded` runs once per load cycle and is the point where
> `IsAvailable` is authoritative. That is also why the catch above logs at Debug — it is a
> diagnostic, and the operator-facing line belongs in one place.

Inside the bridge, **use `TryGetSharedInterface`**:

```csharp
[MethodImpl(MethodImplOptions.NoInlining)]
public bool TryAcquire(IInterfaceManager im)
{
    try
    {
        // Fail-closed on the miss: leaving a stale reference behind would point at a disposed
        // provider after the next handshake rebuild.
        if (!im.TryGetSharedInterface<IRanksApi>(IRanksApi.InterfaceKey, out var api) || api is null)
        {
            _api = null;
            IsAvailable = false;
            return false;
        }

        _api = api;
        IsAvailable = true;
        Attach(api);
        return true;
    }
    catch (Exception ex)
    {
        _logger.LogWarning(ex, "MyModule: could not acquire the Ranks API.");
        _api = null;
        IsAvailable = false;
        return false;
    }
}
```

> [!NOTE]
> **Prefer `TryGetSharedInterface` over `HasSharedInterface` then `GetSharedInterface`.** One call
> instead of two, no window between the check and the fetch, and the `out` parameter is null on a
> miss — so there is a single place to fail closed.

The bridge's own `catch` covers a different failure: a fault *inside* `Attach`, such as a throwing
`Register()`, where it can reset its state properly. The caller's catch handles the one it cannot
see.

---

## 4. Derive from `RanksModuleBase`

```csharp
internal sealed class MyModule : RanksModuleBase
{
    public MyModule(IRanksApi api, ISwiftlyCore core) : base(api, core) { }

    public override string ModuleId => "MyModule";   // your [PluginMetadata] Id

    protected override void OnCoreReady()           { /* migrations, warm-up */ }
    protected override void OnPlayerDataLoaded(RanksPlayerSnapshot p) { }
    protected override void OnPointsChanged(RanksPointsChangedArgs e) { }
    protected override void OnRankChanged(RanksRankChangedArgs e)     { }
    protected override void OnPlayersPurged(IReadOnlyList<ulong> ids) { }
    protected override void OnMaintenanceDue()      { }
}
```

| Member | Gives you |
|--------|-----------|
| `Api` | The `IRanksApi` instance |
| `Core` | `ISwiftlyCore` |
| `ModuleId` | Abstract — core derives your migration ledger from it |
| `ConnectionName` | Core's connection |
| `Table(baseName)` | A table name with the operator's prefix and suffix applied |
| `RegisterMigrations(assembly)` | Hands migrations to core's runner |
| `Register()` / `Unregister()` | Subscribe and unsubscribe |

`Register()` subscribes every handler and then resolves readiness: it calls `OnCoreReady`
immediately if core is already up, otherwise subscribes to `CoreReady`. You never write that branch
yourself.

> [!WARNING]
> **`Register()` is idempotent, and that guard is load-bearing.** The handshake re-runs on every
> plugin load and unload, so an unguarded `+=` is one duplicate subscription per rebuild — and
> duplicate subscriptions mean duplicate awards.

Call `Register()` from `Attach`, and `Unregister()` from `Unload`.

> [!NOTE]
> **`RanksModuleBase` is deliberately not a feature base.** Core's menu is closed to modules, so
> there is no per-player toggle and no menu registration here. Acquisition and JIT isolation stay in
> your own `BasePlugin`, because a constructor parameter typed `IRanksApi` means the caller already
> holds one.

---

## 5. Migrations

Core owns the runner. Register from the handshake, **not** from `Load`:

```csharp
protected override void OnCoreReady()
{
    RegisterMigrations(typeof(MyModule).Assembly);
}
```

Idempotent — core dedupes on `(assembly, pluginId)` and migrates each exactly once per process.

Resolve table names through core:

```csharp
var table = Table("my_stats");   // -> "de_my_stats_s1" on a prefixed server
```

> [!WARNING]
> **Never build a table name yourself and never run your own migration runner.** Your tables would
> miss the operator's prefix and suffix, so a module writing `my_stats` on a server where everything
> else is `de_my_stats_s1` silently creates a second, orphan table.

---

## 6. Scoring

### Additive

```csharp
Api.AddPoints(steamId, 25, "mymodule.objective");
```

That goes through core's gates, the VIP multiplier, one away-from-zero rounding, the per-player
`!togglepointmsg` preference and round-end batching — rather than you reimplementing five things
and drifting from core on each.

`reason` is a **stable key, never prose**. Pass `showMessage: false` if you print your own line.

> [!CAUTION]
> **Do not score from `PointsChanging`.** Subscriber order across modules is undefined and each sees
> the previous one's `Amount`, so two modules scaling the same award compose in an order nobody
> chose. Use it to **veto** (`Cancel = true`) or to adjust *your own* known case, not to score.

> [!WARNING]
> **Do not register game-event hooks for scoring.** Core already hooks them; a second subscriber
> means double-counting.

### Claiming a kill

```csharp
Api.SetKillArbiter(this);   // implements IRanksKillArbiter

public RanksKillClaim? ClaimKill(RanksKillContext ctx)
{
    if (!ctx.Attributes.Contains(RanksKillAttributes.NoScope)) return null;
    return new RanksKillClaim("mymodule.noscope", 10);
}
```

Core asks **before** awarding, which is the only ordering under which `SuppressCoreAwards` is
expressible. Return `null` to leave the kill to core.

Runs on the game thread inside core's award path — return fast, and do not touch the database.

At most one arbiter is active; a second registration replaces the first.

### Absolute scoring

An absolute module replaces core's scoring entirely. The operator sets
`Rank.UseCoreRankingLogic: false`; core then awards nothing but keeps persistence, the ladder, the
scoreboard and the commands.

Read `GetPointSettings()` for the operator's stated intent — `MinPlayers`, `StartPoints`,
`MinPoints`, `WarmupPoints`, `PointsForBots` — and honour it yourself, rather than asking the
operator to configure the same thing twice.

> [!WARNING]
> **At most one absolute module may run, and core does not police it.** Warn at startup if you see
> `ArePointsEnabled` still true; do not override core's config.

---

## 7. Changing the scoreboard

```csharp
Api.SetDisplayOverride(player, new RanksDisplayOverride(
    Points: stored - threshold,
    RankMode: RanksDisplayModes.Competitive,
    TagPrefix: "[P2] "));
```

> [!CAUTION]
> **Never write `Clan`, `CompetitiveRankType` or `CompetitiveRanking` yourself.** Core rewrites all
> three on every apply, so a module writing them fights core on a repeating timer and produces
> flicker.

Every field is optional; `null` keeps core's answer. Core resolves the tier, the icon and the tag
from the overlay, so they move together.

Session-scoped and never persisted — re-apply from `OnPlayerDataLoaded` if it should survive a
reconnect, and clear it in `Unload` so a deduction is not left on screen with nothing maintaining
it.

---

## 8. Configuration

Bind off the configuration root SwiftlyS2 already owns and watches, so a save reloads live:

```csharp
Core.Configuration
    .InitializeJsonWithModel<MyConfig>("config.jsonc", "MySection", true)
    .Configure(builder => builder.AddJsonFile(
        Core.Configuration.GetConfigPath("config.jsonc"),
        optional: false, reloadOnChange: true));

_config = Core.Configuration.Manager.GetSection("MySection").Get<MyConfig>() ?? new MyConfig();

_reload = ChangeToken.OnChange(Core.Configuration.Manager.GetReloadToken, () =>
{
    _config = Core.Configuration.Manager.GetSection("MySection").Get<MyConfig>() ?? new MyConfig();
    // re-apply
});
```

`addMissingKeys: true` is the third argument — a plugin upgrade inserts new keys into an existing
file with their defaults, leaving the operator's values and formatting alone.

> [!WARNING]
> **`GetConfigPath` is required.** `AddJsonFile` resolves relative to the process working directory,
> not the plugin folder, so a bare filename reads the wrong file or nothing at all.

> [!NOTE]
> **The binder *appends* file entries onto model defaults for list-shaped settings.** A default
> alias cannot be removed by deleting its line — only by overriding the whole list. Dedupe on load
> if that matters.

Command names stay **restart-only**: renaming one needs the old registration dropped, which a
reload cannot do.

---

## 9. Publish a contract of your own

If other plugins should read your data, publish your own shared interface — `Ranks.MyModule.Api.v1`
— and ship a `MyModule.Contract.dll` alongside your plugin.

Consumers reference it with `Private="false"` and follow the same isolation rules against *your*
contract.

> [!CAUTION]
> **Additive only after 1.0.** There is no package registry and therefore no version negotiation: a
> renamed or re-signed member is a `MissingMethodException` at call time rather than a build error
> anyone sees.

---

## Checklist

- [ ] `Ranks.Contract` referenced with `Private="false"`
- [ ] Exactly one file names contract types; fields are `object?`; every entry point is `NoInlining`
- [ ] The `try`/`catch` is at the **call site**, not inside the bridge
- [ ] Acquired with `TryGetSharedInterface`, failing closed on the miss
- [ ] Acquire from **both** `UseSharedInterface` and `OnSharedInterfaceInjected`
- [ ] Missing core logs a warning from `OnAllPluginsLoaded` and idles — never fails the host
- [ ] `Register()` from the handshake, `Unregister()` from `Unload`
- [ ] Migrations registered from `OnCoreReady`, table names through `Table(...)`
- [ ] Points written through `AddPoints` — not from `PointsChanging`, not from your own event hooks
- [ ] Scoreboard changed through the overlay — never by writing `Clan` or the rank fields
- [ ] Overlays cleared in `Unload`

---

## Next steps

- [API Reference](API-Reference) — every member in detail
- [Modules](Modules) — the four kinds and what composes
- [Building](Building) — building and packaging
