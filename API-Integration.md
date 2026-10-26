# API Integration

How to build a module that attaches to Ranks.

The four official modules are the reference implementations — each is small enough to read in one
sitting, and `Ranks_Prestige` is the smallest.

---

## 1. Reference the contract

Reference `Ranks.Contract.dll` from core's `resources/exports/`, with `Private="false"`:

```xml
<Reference Include="Ranks.Contract">
  <HintPath>..\..\Ranks\resources\exports\Ranks.Contract.dll</HintPath>
  <Private>false</Private>
</Reference>
```

> [!WARNING]
> **`Private="false"` is not optional.** Copying the contract next to your plugin means the host
> loads a second copy, and binding silently stops matching — the types are no longer the same types.
> The same applies to a module's own published contract.

---

## 2. The JIT isolation rule

> [!CAUTION]
> **This is the one mistake that takes the whole server down rather than just your module.**
>
> The CLR resolves every type a method *names* when it JITs that method. On a box without Ranks, a
> field typed `IRanksApi` is enough to throw `FileNotFoundException` — **at the caller's frame**,
> where your own `try`/`catch` cannot see it — and SwiftlyS2 then reports "Hosting failed to start"
> for **every plugin installed**.

Three rules:

1. **Exactly one file in your plugin may name a `Ranks.Contract` type.** Call it `RanksBridge.cs`.
   The rule is "one file", not "one class" — put the module class in it too.
2. **Every member of that file touching a contract type is
   `[MethodImpl(MethodImplOptions.NoInlining)]`.** Inlining would drag the type name into the
   caller, which is the one frame that has to stay clean.
3. **Fields holding contract instances are typed `object?`**, not `IRanksApi`. A field of the
   interface type makes *every* method of the class a JIT hazard, not only the marked ones.

Everywhere else in your plugin reads a plain `bool IsAvailable`.

> [!CAUTION]
> **The `try`/`catch` must sit in the *caller*, not in the bridge.** The resolution failure happens
> while the CLR JITs the bridge method, which is *before* its body — and therefore before its own
> `catch` — ever runs. A `try` inside the bridge catches runtime faults only; it can never catch
> this one. Put it at the call site, where the exception actually surfaces.

Together those two make the failure containable: `NoInlining` keeps the hazard inside a method the
caller can guard, and the caller's `catch` is what turns "takes the host down" into "this module is
idle".

> [!NOTE]
> **Audit by grepping the *field name* (`_api`, `_module`), not the type name.** The type name only
> appears in the one legal place; the field is what leaks.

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

This bridge-level `catch` still earns its place, but for a different failure: a fault *inside*
`Attach`, such as a throwing `Register()` or a failed migration hand-off, where the bridge can
reset its own state properly. The caller's catch handles the one it cannot see.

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

Reference FluentMigrator **compile-only**, exactly as core and the official modules do — core
supplies the runtime:

```xml
<PackageReference Include="FluentMigrator" Version="8.*"
                  ExcludeAssets="runtime" PrivateAssets="all" />
```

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

Follow core's pattern exactly — no `ServiceCollection`, no `IOptionsMonitor`:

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
— and ship a `MyModule.Contract.dll` in your `resources/exports/`.

Consumers reference it with `Private="false"` and follow the same JIT isolation rule against *your*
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
- [ ] FluentMigrator referenced compile-only
- [ ] Points written through `AddPoints` — not from `PointsChanging`, not from your own event hooks
- [ ] Scoreboard changed through the overlay — never by writing `Clan` or the rank fields
- [ ] Overlays cleared in `Unload`

---

## Next steps

- [API Reference](API-Reference) — every member in detail
- [Modules](Modules) — the four kinds and what composes
- [Building](Building) — building and packaging
