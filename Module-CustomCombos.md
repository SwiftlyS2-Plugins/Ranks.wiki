# Ranks_CustomCombos

Your own kill combinations, such as a no-scope headshot or a grenade double kill. **Kind: additive** — combo points are added to core's kill points. Beside an absolute module such as EloPoints, combos are counted but pay nothing. Requires Ranks 1.1.0+.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!combos` | `!mycombos` | None | Your combos, most landed first |

Also under `!rank` → Statistics. With [seasons](#seasons) on, it opens this season's combos, plus All time and Previous seasons. See [Menus](Menus).

---

## Configuration

`addons/swiftlys2/configs/plugins/Ranks_CustomCombos/config.jsonc`

```jsonc
{
  "Combos": {
    "SuppressCoreAwards": false,
    "Rules": {},
    "Database": {
      "FlushIntervalSeconds": 120
    },
    "General": {
      "DetailedLogging": false
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `SuppressCoreAwards` | `false` | A combo replaces core's kill points instead of adding to them |
| `Rules` | `{}` | The combos, by name |
| `Database.FlushIntervalSeconds` | `120` | Save interval. Minimum `15`. Restart to apply |
| `General.DetailedLogging` | `false` | Extra console logging |

No combos ship by default — copy some from the module's `resources/examples/combos.jsonc`.

### Combo fields

| Field | Default | Description |
|-------|---------|-------------|
| `RequiresAll` | — | Attributes that must all be present. Required |
| `RequiresNone` | `[]` | Attributes that must be absent |
| `Count` | `1` | Matching kills needed on the same tick, such as one grenade |
| `Points` | — | Points paid. Required, not `0` |
| `Message` | `combo.<name>` | Translation key for the chat message |

```jsonc
{
  "Combos": {
    "Rules": {
      "noscope_hs": {
        "RequiresAll": [ "headshot", "noscope" ],
        "Points": 10
      },
      "nade_double": {
        "RequiresAll": [ "weapon_class:grenade" ],
        "Count": 2,
        "Points": 75
      }
    }
  }
}
```

Add a `combo.<name>` line to the module's `resources/translations/en.jsonc` for each combo, or chat shows the bare name.

---

## Attributes

### Flags

| Attribute | The kill |
|-----------|----------|
| `assistedflash` | Was set up by someone else's flash |
| `attackerblind` | Was made while flashed |
| `attackerinair` | Was made mid-air |
| `dominated` | Started a domination |
| `headshot` | Was a headshot |
| `noscope` | Was a no-scope |
| `penetrated` | Went through a surface |
| `revenge` | Was revenge on a dominator |
| `team_kill` | Was on a teammate |
| `thrusmoke` | Went through smoke |

### Valued

| Attribute | Matches |
|-----------|---------|
| `distance:<units>` | At least that far. `2000` ≈ 50 m |
| `hitgroup:<n>` | That hitgroup: `1` head, `2` chest, `3` stomach, `4`/`5` arms, `6`/`7` legs |
| `weapon:<classname>` | That weapon, such as `weapon:weapon_ak47` |

### Derived

| Attribute | Matches |
|-----------|---------|
| `first_blood` | The round's first kill |
| `weapon_class:<class>` | `knife`, `grenade`, `inferno`, `taser`, `pistol`, `smg`, `rifle`, `sniper`, `shotgun` or `heavy` |

An unknown attribute skips that combo, with a console message naming it.

---

## Matching rules

- One combo per kill: the matching combo with the most `RequiresAll` attributes wins. Ties go to file order.
- `Count` above `1` can't be combined with `SuppressCoreAwards`.
- `SuppressCoreAwards` replaces `kill`, bonus and weapon awards — never killstreaks.
- Combos follow core's gates, VIP multiplier and chat settings.
- Beside an absolute module such as EloPoints, combos are counted but pay nothing, with or without `SuppressCoreAwards`.

---

## Seasons

Counts are kept for all time (`ranks_combos`) and per season (`ranks_combos_period`). A reset clears the player's counts — with seasons on, the current season's only. A purge clears everything. A reset or purge that fails is retried with the next save. One the database refuses three times is dropped, with an error in the log. Connection failures, deadlocks, lock waits and timeouts the database driver reports as transient never count toward the three.

Without schema-change rights, create `ranks_combos_period` by hand before upgrading: `ranks_combos`'s columns plus `period BIGINT NOT NULL`, primary key `(steam_id, combo_key, period)`, with your prefix and suffix.

---

## API

Publishes `Ranks.CustomCombos.Api.v1`. Reference `resources/exports/Ranks_CustomCombos.Contract.dll` from the release zip with `Private="false"`.

```csharp
public interface ICustomCombosApi
{
    const string InterfaceKey = "Ranks.CustomCombos.Api.v1";
    const long AllTime = -1;

    Task<IReadOnlyList<ComboStatRow>> GetCombosAsync(ulong steamId);
    Task<IReadOnlyList<ComboStatRow>> GetCombosAsync(ulong steamId, long period);
    Task<ComboStatRow?> GetComboAsync(ulong steamId, string comboKey);
    Task<ComboStatRow?> GetComboAsync(ulong steamId, string comboKey, long period);
    IReadOnlyList<string> ConfiguredCombos { get; }
    string GetComboName(string comboKey);
}
```

- Without `period`, or with `AllTime`: lifetime counts. Otherwise a period id from core (`IRanksApi.CurrentPeriod`, `GetPeriodsAsync()`).
- Unsaved counts are included in lifetime and current-season results.
- `ConfiguredCombos` lists every loaded combo, landed or not.
- `GetComboName` returns the name `!combos` shows.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Nothing is awarded | No combos configured | Copy from `resources/examples/combos.jsonc` |
| Warning "owns scoring, so combos are still counted but pay no points" | An absolute module such as EloPoints owns every player's points | Expected |
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| A combo was skipped at load | Unknown attribute, empty `RequiresAll`, zero `Points`, or `Count` with suppression | The console names the combo and the reason |
| Chat shows `noscope_hs` instead of words | No `combo.noscope_hs` translation | Add it to `resources/translations/en.jsonc` |
| A combo never fires | A more specific combo wins | Check for an overlapping combo with more attributes |
| Points look doubled | Combos add to core's points by default | Enable `SuppressCoreAwards` to replace instead |
| **Before seasons** lists no combos | Per-season counts start when seasons are switched on | Expected — they're in **All time** |
| Nothing recorded once seasons are on | `ranks_combos_period` is missing | Check the startup log, then create the table — see [Seasons](#seasons) |
| Error "gave up resetting" or "gave up deleting" | The database refused the delete three times: no `DELETE` permission, or `ranks_combos_period` is missing, which a purge needs even with seasons off | Fix what the error names, then reset the player again; purged players' rows go at the next server start |
