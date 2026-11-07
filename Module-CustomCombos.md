# Ranks_CustomCombos

Operator-defined kill combinations. **Kind: additive** by default; a matched combo pays on top of core's kill award. Tables: `ranks_combos` (all time), `ranks_combos_period` (per season). Requires Ranks 1.1.0 or newer.

Core prices single attributes. This module prices combinations of them.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!combos` | `!mycombos` | None | The combos you have landed, highest first |

Also listed as **Combos** under `!rank` → Statistics — the command is a shortcut to the same menu. With [seasons](Database#seasons) on, it opens this season's combos — see [Seasons](#seasons). See [Menus](Menus).

---

## Configuration

`addons/swiftlys2/plugins/Ranks_CustomCombos/config.jsonc`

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

No combos ship by default. Copy what you want from `resources/examples/combos.jsonc`.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `SuppressCoreAwards` | bool | `false` | A matched combo replaces core's kill award instead of adding to it |
| `Rules` | object | `{}` | The combos, keyed by name |
| `Database.FlushIntervalSeconds` | int | `120` | Write interval. Minimum 15 |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

### Per-combo fields

| Field | Default | Description |
|-------|---------|-------------|
| `RequiresAll` | — | Every attribute must be present. Required |
| `RequiresNone` | `[]` | None of these may be present |
| `Count` | `1` | Matching kills needed on the same tick |
| `Points` | — | What it pays. Required, non-zero |
| `Message` | `combo.<name>` | Translation key for the chat line |

```jsonc
{
  "Combos": {
    "Rules": {
      "noscope_hs":  { "RequiresAll": [ "headshot", "noscope" ], "Points": 10 },
      "nade_double": { "RequiresAll": [ "weapon_class:grenade" ], "Count": 2, "Points": 75 }
    }
  }
}
```

Add a `combo.<name>` entry to `resources/translations/en.jsonc` for each combo. A missing key falls back to the bare combo name.

---

## Attributes

### Flags

| Attribute | True when |
|-----------|-----------|
| `assistedflash` | Someone else's flash set the kill up |
| `attackerblind` | The attacker was flashed |
| `attackerinair` | The attacker's feet were off the ground |
| `dominated` | The kill started a domination |
| `headshot` | The kill was a headshot |
| `noscope` | Fired without scoping |
| `penetrated` | The bullet went through a surface |
| `revenge` | The kill was revenge on a dominator |
| `team_kill` | Attacker and victim on the same team |
| `thrusmoke` | The bullet passed through smoke |

Core does not price `attackerinair`, `assistedflash`, `dominated` or `revenge` at all.

### Valued

| Attribute | Matches |
|-----------|---------|
| `distance:<units>` | At or past that many source units. `2000` ≈ 50 m |
| `hitgroup:<n>` | That exact hitgroup — `1` head, `2` chest, `3` stomach, `4`/`5` arms, `6`/`7` legs |
| `weapon:<classname>` | That exact weapon, e.g. `weapon:weapon_ak47` |

### Derived

| Attribute | True when |
|-----------|-----------|
| `first_blood` | The first kill of the round |
| `weapon_class:<class>` | One of `knife` `grenade` `inferno` `taser` `pistol` `smg` `rifle` `sniper` `shotgun` `heavy` |

An unknown attribute is reported at load with the combo named, and skipped.

---

## Matching

Core hands this module the kill's attributes before awarding anything, and awards the claim through its own pipeline — so combos get core's gates, the VIP multiplier, rounding, the per-player XP-messages preference and round-end batching.

Rules are tried most-specific first; the first whose `Count` is satisfied wins. Only one combo pays per kill: given `[headshot, noscope] = 10` and `[headshot, noscope, penetrated] = 25`, a no-scope wallbang headshot pays 25, not 35. Ties go to config order.

A combo is counted whenever it matches, including when a gate refuses the points. The exceptions are the gates that drop the death event itself — with core's `BotsEnabled` or `WarmupPoints` off, those kills never reach this module.

---

## `Count` and suppression

`Count` is same-tick only — for one grenade killing three players, not a streak. `Count` above 1 with `SuppressCoreAwards` is rejected at load, because core asks per kill and the earlier kills are already paid by the time the last arrives.

Suppression covers `kill`, attribute awards and weapon class. It does **not** cover the killstreak, and never the `kills` / `deaths` / `assists` counters. A kill matching no combo is unaffected.

Do not enable `SuppressCoreAwards` alongside an absolute rating module.

---

## Seasons

The module has no season setting of its own: it follows core's [seasons](Database#seasons) (`Database.VirtualPurgeMode` / `VirtualPurgeDays`). With seasons on, every combo is added to its lifetime total in `ranks_combos`, as always, and to its season's total in `ranks_combos_period`. Counts still waiting to be written when a season ends are filed under the season they were landed in.

| Screen | Seasons off | Seasons on |
|--------|-------------|------------|
| `!combos` | Lifetime counts | This season's counts, under an **All time** row and a **Previous seasons** row |
| **All time** | — | Lifetime counts |
| **Previous seasons** | — | Pick a finished season to see its counts |

Counts are kept per season only from the moment seasons are switched on, and from 1.1.0 on. Everything earlier is in **All time**, so **Before seasons** lists no combos.

With seasons off nothing is written to `ranks_combos_period`, and `!combos` shows the lifetime list it always did.

### Resets and purges

| Ranks action | Combo counts |
|--------------|--------------|
| `!resetrank`, `!resetmyrank`, **Settings → Reset my rank**, seasons off | All of the player's counts are deleted |
| The same, seasons on | This season's counts are deleted and taken off the lifetime total. Earlier seasons stay |
| [`Database.PurgeDays`](Database#purging) purge | All of the player's rows, lifetime and per season, are deleted |
| Server start | Rows of players Ranks no longer has — left by a purge while this module was not loaded — are deleted |

On a host that does not allow schema changes, create `ranks_combos_period` by hand before upgrading: `ranks_combos`'s columns plus `period BIGINT NOT NULL`, primary key `(steam_id, combo_key, period)`, with your table prefix and suffix.

---

## API

Publishes `Ranks.CustomCombos.Api.v1`. `Ranks_CustomCombos.Contract.dll` ships in this module's release zip twice — under `resources/exports/`, the copy every other plugin binds to, and beside `Ranks_CustomCombos.dll`, so the module still loads when it is installed on an already-running server. Reference it with `Private="false"`.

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

The async methods include the unflushed session counts. The overloads without a period read lifetime counts, as in 1.0, and so does `AllTime`. Any other `period` is a season id from core — `IRanksApi.CurrentPeriod` or an entry of `GetPeriodsAsync()` — and unflushed counts join only a read of the current season. `ConfiguredCombos` reads the loaded rule set, so it lists combos nobody has landed yet. `GetComboName` is the name `!combos` shows — the `combo.<key>` translation with chat colour tokens stripped, or the bare key when there is none. Combo keys are operator-defined, so the set is server-specific.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Nothing is awarded | No combos configured | Copy from `resources/examples/combos.jsonc` |
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| A combo was skipped at load | Unknown attribute, empty `RequiresAll`, zero `Points`, or `Count` with suppression | The log names the combo and the reason |
| Chat shows `noscope_hs` instead of words | No `combo.noscope_hs` translation | Add it to `resources/translations/en.jsonc` |
| A combo never fires | A more specific combo is winning | Check for an overlapping combo with more attributes |
| Points look doubled | Additive mode is intended | Enable `SuppressCoreAwards` to replace instead |
| **Before seasons** lists no combos | Counts are kept per season only from when seasons were switched on | Expected — they are in **All time** |
| No combo is recorded at all once seasons are on | `ranks_combos_period` is missing, and every write needs it with seasons on | Check the startup log for the migration error, then create the table — see [Seasons](#seasons) |
