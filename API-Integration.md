# API Integration

How to build a plugin that consumes the Ranks API. The four official modules are the reference implementations.

Shared-interface key: `Ranks.Api.v1`.

---

## 1. Reference the contract

`Ranks.Contract.dll` ships in the Ranks release zip under `resources/exports/`.

```xml
<Reference Include="Ranks.Contract">
  <HintPath>path\to\Ranks.Contract.dll</HintPath>
  <Private>false</Private>
</Reference>
```

`Private="false"` is required. Two copies of the contract are two type identities for one interface, and binding stops matching with no build error.

---

## 2. Isolate the contract types

Your plugin must load on a server where Ranks is absent. The CLR resolves every type a method names when it prepares that method, so a missing contract assembly throws in the **caller's** frame — a `try`/`catch` inside the method never sees it. An escape from `UseSharedInterface` or `OnSharedInterfaceInjected` is not caught by SwiftlyS2 and brings down the host.

1. Only one file may name a `Ranks.Contract` type.
2. Every member of that file touching a contract type is `[MethodImpl(MethodImplOptions.NoInlining)]`.
3. Fields holding contract instances are typed `object?`. Everywhere else reads a plain `bool`.
4. The `try`/`catch` goes at the call site.

---

## 3. Acquire the API

Not in `Load` — the shared interface does not exist yet there.

```csharp
public override void UseSharedInterface(IInterfaceManager im) => Acquire(im);
public override void OnSharedInterfaceInjected(IInterfaceManager im) => Acquire(im);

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

Both overrides, because the handshake re-runs on every plugin load and unload.

Inside the bridge:

```csharp
[MethodImpl(MethodImplOptions.NoInlining)]
public bool TryAcquire(IInterfaceManager im)
{
    try
    {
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

`TryGetSharedInterface` nulls its `out` parameter on a miss, so one branch fails closed. Never early-return without assigning — a stale reference points at a disposed provider after the next rebuild.

Report absence from `OnAllPluginsLoaded`, which runs once per load cycle:

```csharp
public override void OnAllPluginsLoaded()
{
    if (!_bridge.IsAvailable)
        _logger.LogWarning("MyModule: the Ranks plugin is not present, so this module is idle.");
}
```

---

## 4. Derive from `RanksModuleBase`

```csharp
internal sealed class MyModule : RanksModuleBase
{
    public MyModule(IRanksApi api, ISwiftlyCore core) : base(api, core) { }

    public override string ModuleId => "MyModule";   // your [PluginMetadata] Id

    protected override void OnCoreReady()           { }
    protected override void OnPlayerDataLoaded(RanksPlayerSnapshot p) { }
    protected override void OnPlayerDataSaved(RanksPlayerSnapshot p)  { }
    protected override void OnPointsChanging(RanksPointsChangingArgs e) { }
    protected override void OnPointsChanged(RanksPointsChangedArgs e) { }
    protected override void OnRankChanged(RanksRankChangedArgs e)     { }
    protected override void OnPlayersPurged(IReadOnlyList<ulong> ids) { }
    protected override void OnMaintenanceDue()      { }
    protected override void OnPeriodChanged(RanksPeriodChangedArgs e) { }   // Ranks 1.1.0+
    protected override void OnPlayerReset(RanksPlayerResetArgs e)     { }   // Ranks 1.1.0+
}
```

| Member | Description |
|--------|-------------|
| `Api` | The `IRanksApi` instance |
| `Core` | `ISwiftlyCore` |
| `ModuleId` | Abstract. Core derives your migration ledger from it |
| `ConnectionName` | Core's connection |
| `Table(baseName)` | A table name with the operator's prefix and suffix applied |
| `RegisterMigrations(assembly)` | Hands migrations to core's runner |
| `Register()` / `Unregister()` | Subscribe and unsubscribe. Both idempotent |

`Register()` subscribes every handler, then calls `OnCoreReady` immediately if core is already up or subscribes to `CoreReady` otherwise. Call it from the bridge's `Attach` and `Unregister()` from `Unload`.

The handshake re-runs on every plugin load and unload, so an unguarded `+=` is one duplicate subscription per rebuild.

---

## 5. Migrations

```csharp
protected override void OnCoreReady() => RegisterMigrations(typeof(MyModule).Assembly);

var table = Table("my_stats");   // -> "de_my_stats_s1" on a prefixed server
```

Core owns the runner and dedupes on `(assembly, pluginId)`. Register from the handshake, not `Load`.

Never build a table name yourself and never run your own migration runner — your tables would miss the operator's prefix and suffix.

---

## 6. Scoring

### Additive

```csharp
Api.AddPoints(steamId, 25, "mymodule.objective");
```

Goes through core's gates, the VIP multiplier, rounding, the per-player XP-messages preference and round-end batching. `reason` is a stable key, never prose. Pass `showMessage: false` to print your own line.

Do not score from `PointsChanging` — subscriber order across modules is undefined and each sees the previous one's `Amount`. Use it to veto (`Cancel = true`) or adjust your own known case.

Do not register game-event hooks for scoring. Core already hooks them.

### Claiming a kill

```csharp
Api.SetKillArbiter(this);   // implements IRanksKillArbiter

public RanksKillClaim? ClaimKill(RanksKillContext ctx)
{
    if (!ctx.Attributes.Contains(RanksKillAttributes.NoScope)) return null;
    return new RanksKillClaim("mymodule.noscope", 10);
}
```

Core asks before awarding, so `SuppressCoreAwards` is expressible. Return `null` to leave the kill to core. Runs on the game thread inside core's award path — return fast and do not touch the database. At most one arbiter is active; a second registration replaces the first.

### Absolute

The operator sets `Rank.UseCoreRankingLogic: false` and core stops awarding while keeping persistence, the rank ladder, the scoreboard and the commands. Read `GetPointSettings()` for `MinPlayers`, `StartPoints`, `MinPoints`, `WarmupPoints` and `BotsEnabled` and honour them yourself. At most one absolute module may run; core does not police it.

---

## 7. Changing the scoreboard

```csharp
Api.SetDisplayOverride(player, new RanksDisplayOverride(
    Points: stored - threshold,
    RankMode: RanksDisplayModes.Competitive,
    TagPrefix: "[P2] "));
```

Every field is optional; `null` keeps core's answer. Core resolves the tier, the icon and the tag from the overlay. Never write `Clan`, `CompetitiveRankType` or `CompetitiveRanking` yourself — core rewrites all three on every apply.

Overlays are session-scoped and never persisted. Re-apply from `OnPlayerDataLoaded` to survive a reconnect, and clear them in `Unload`.

---

## Contributing a menu entry

Your screen appears under core's **Statistics** category beside its own counters,
so a player finds it without knowing your command exists.

```csharp
protected override void OnCoreReady() =>
    RegisterMenuEntry(
        RanksMenuSections.Statistics,
        Core.Localizer["menu.mystats.title"],   // yours — core ships no key for it
        _menus.Build,                            // Func<IPlayer, IMenu?>
        order: 10);
```

Build the menu with your **own** `Core.Menu`. Core nests what you return, and a
menu with no parent of its own is adopted by the row that opened it — which is
what makes the player's back key land back on Statistics.

```csharp
public IMenu Build(IPlayer player) =>
    Core.Menu.CreateMenu("mymodule.stats")
        .WithTitle(Core.Localizer["menu.mystats.title"])
        .WithItemsPerPage(8)
        .Add(new PagedCollectionComponent<MyStatRow>(async () =>
            await _api.GetRowsAsync(player.SteamID).ConfigureAwait(false))
        {
            Formatter  = r => Core.Localizer["menu.mystats.row", r.Name, r.Value],
            EmptyText  = Core.Localizer["menu.mystats.empty"],
            FailedText = Core.Localizer["menu.mystats.error"],
        })
        .Build();
```

**`TItem` is your row type, never `IMenuComponent`.** The component renders each
item through `Formatter`, which defaults to `ToString()` — passing components
draws their type name on every line.

A row is one centred line and clips at roughly **42 characters**. Keep the format
short, and put anything sentence-length in chat instead.

**`Build` runs on the game thread — never block in it.** Do the database work
inside `PagedCollectionComponent`, which is built for exactly this; the example
above is the whole pattern.

The menu file itself names no `Ranks.Contract` type, so it needs none of the
`[NoInlining]` isolation from §2 — only the `RegisterMenuEntry` call does, and
that belongs in the bridge file alongside your other contract calls.

You do not need to unregister: `RanksModuleBase.Unregister` drops your entries
unconditionally, because an entry that outlives your module is a delegate into an
unloaded assembly load context.

Keep your own command as a shortcut to the same menu rather than a second
surface — that is what stops the two disagreeing.

---

## 8. Configuration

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
});
```

The third argument to `InitializeJsonWithModel` inserts keys missing from an existing file. `GetConfigPath` is required — `AddJsonFile` resolves relative to the process working directory.

The binder appends a file's array onto a non-empty list default, so `Get<MyConfig>()` turns `["b"]` over a default of `["a"]` into `["a", "b"]`. For a list the operator must be able to replace, bind onto an empty list and fall back to the default only when the file lacks the key; Ranks does this for `Aliases` and `Vip.Flags`. Command names are restart-only.

---

## 9. Publish your own contract

Publish a shared interface such as `Ranks.MyModule.Api.v1` and ship a `MyModule.Contract.dll` alongside your plugin. Consumers reference it with `Private="false"` and apply the same isolation rules against your contract.

The API is additive-only after 1.0: a renamed or re-signed member is a `MissingMethodException` at call time, not a build error.

---

## Checklist

- [ ] `Ranks.Contract` referenced with `Private="false"`
- [ ] One file names contract types; fields are `object?`; entry points are `NoInlining`
- [ ] `try`/`catch` at the call site, not inside the bridge
- [ ] Acquired with `TryGetSharedInterface`, failing closed on the miss
- [ ] Acquired from both `UseSharedInterface` and `OnSharedInterfaceInjected`
- [ ] Absence reported from `OnAllPluginsLoaded`
- [ ] `Register()` from the handshake, `Unregister()` from `Unload`
- [ ] Migrations from `OnCoreReady`, table names through `Table(...)`
- [ ] Points through `AddPoints`, not `PointsChanging` or your own event hooks
- [ ] Scoreboard through the overlay, never by writing `Clan` or the rank fields
- [ ] Overlays cleared in `Unload`
