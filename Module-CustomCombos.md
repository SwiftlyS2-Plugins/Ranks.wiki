# Ranks_CustomCombos

Operator-defined kill combinations. **Kind: additive** by default; a matched combo pays on top of core's kill award. Table: `ranks_combos`.

Core prices single attributes. This module prices combinations of them.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!combos` | `!mycombos` | None | The combos you have landed, highest first |

Also listed as **Combos** under `!rank` → Statistics — the command is a shortcut to the same menu. See [Menus](Menus).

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

## API

Publishes `Ranks.CustomCombos.Api.v1`. `Ranks_CustomCombos.Contract.dll` ships in this module's release zip twice — under `resources/exports/`, the copy every other plugin binds to, and beside `Ranks_CustomCombos.dll`, so the module still loads when it is installed on an already-running server. Reference it with `Private="false"`.

```csharp
public interface ICustomCombosApi
{
    const string InterfaceKey = "Ranks.CustomCombos.Api.v1";

    Task<IReadOnlyList<ComboStatRow>> GetCombosAsync(ulong steamId);
    Task<ComboStatRow?> GetComboAsync(ulong steamId, string comboKey);
    IReadOnlyList<string> ConfiguredCombos { get; }
    string GetComboName(string comboKey);
}
```

Both async methods include the unflushed session counts. `ConfiguredCombos` reads the loaded rule set, so it lists combos nobody has landed yet. `GetComboName` is the name `!combos` shows — the `combo.<key>` translation with chat colour tokens stripped, or the bare key when there is none. Combo keys are operator-defined, so the set is server-specific.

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
