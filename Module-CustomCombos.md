# Ranks_CustomCombos

Operator-defined kill combinations. **Kind: additive** by default — a matched combo pays on top of
core's kill award. It can also be configured to replace it.

Core prices single attributes (`headshot`, `noscope`, `knife_kill`). This module prices
**combinations** of them, which core deliberately does not.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!combos` | `!mycombos` | None | The combos you have landed, highest first |

---

## Configuration

Config file: `addons/swiftlys2/plugins/Ranks_CustomCombos/config.jsonc`

<details open>
<summary>Default <code>config.jsonc</code></summary>

```jsonc
{
  "Combos": {
    "SuppressCoreAwards": false,

    // Empty on purpose. What a combination is worth is a balance decision, not a default.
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

</details>

> [!NOTE]
> **No combos ship by default.** Copy what you want from `resources/examples/combos.jsonc` — what a
> combination is worth is a balance decision, not something a plugin should guess.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `SuppressCoreAwards` | bool | `false` | A matched combo **replaces** core's kill award instead of adding to it |
| `Rules` | object | `{}` | The combos, keyed by name |
| `Database.FlushIntervalSeconds` | int | `120` | How often counts are written; minimum 15 |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

### Per-combo fields

| Field | Default | Description |
|-------|---------|-------------|
| `RequiresAll` | — | Every attribute must be present. **Required** |
| `RequiresNone` | `[]` | None of these may be present |
| `Count` | `1` | Matching kills needed **on the same tick** |
| `Points` | — | What it pays. **Required**, non-zero |
| `Message` | `combo.<name>` | Translation key for the chat line |

---

## The attribute vocabulary

Combos are yours; the vocabulary is not.

### Flags

Named for the death-event field they read, so a name can be checked against an event dump.

| Attribute | True when |
|-----------|-----------|
| `assistedflash` | Someone else's flash set the kill up |
| `attackerblind` | The attacker was flashed |
| `attackerinair` | The attacker's feet were off the ground |
| `dominated` | The kill started a domination |
| `headshot` | The kill was a headshot |
| `noscope` | Fired without scoping |
| `penetrated` | The bullet went through a surface — a wallbang |
| `revenge` | The kill was revenge on a dominator |
| `team_kill` | Attacker and victim on the same team |
| `thrusmoke` | The bullet passed through smoke |

> [!NOTE]
> **Four of these core does not price at all** — `attackerinair`, `assistedflash`, `dominated` and
> `revenge`. A one-attribute combo on any of them is the only way to score it.

### Valued

These take a value after a colon.

| Attribute | Matches |
|-----------|---------|
| `distance:<units>` | At or past that many source units — `2000` ≈ 50 m |
| `hitgroup:<n>` | That exact hitgroup — `1` head, `2` chest, `3` stomach, `4`/`5` arms, `6`/`7` legs |
| `weapon:<classname>` | That exact weapon, e.g. `weapon:weapon_ak47` |

### Derived

| Attribute | True when |
|-----------|-----------|
| `first_blood` | The first kill of the round |
| `weapon_class:<class>` | One of `knife` `grenade` `inferno` `taser` `pistol` `smg` `rifle` `sniper` `shotgun` `heavy` |

An unknown attribute is reported at load with the combo named, and skipped — it does not silently
never match.

---

## Example

<details open>
<summary>Two combos, for reference</summary>

```jsonc
{
  "Combos": {
    "SuppressCoreAwards": false,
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

</details>

Add a `combo.<name>` entry to `resources/translations/en.jsonc` for each combo. A missing key falls
back to the bare combo name rather than printing a raw marker.

---

## How it works

**Core asks this module what to do with a kill before it awards anything**, and awards the answer
through its own pipeline.

**Matching.** Core computes the kill's attributes once and hands them over. Rules are tried
most-specific first; the first whose `Count` is satisfied wins.

> [!NOTE]
> **Several combos can match one kill, but only one pays.** Given `[headshot, noscope] = 10` and
> `[headshot, noscope, penetrated] = 25`, a no-scope wallbang headshot pays **25, not 35**. Ties go
> to config order, so reordering the file changes which of two equally specific combos wins.

**Awarding.** Because the claim runs through core, it gets core's gates, the VIP multiplier, one
away-from-zero rounding, the per-player `!togglepointmsg` preference and round-end batching for
free — rather than this module reimplementing five things and drifting.

That ordering is also what makes `SuppressCoreAwards` possible at all: a plugin watching the death
event on its own cannot stop core, and plugin order is not guaranteed.

**Counting.** A combo is counted whenever it matches, including when a gate refuses the points —
points are a judgement, counters are facts. The exceptions are the two gates that drop the death
event itself: with core's `PointsForBots` off a bot-involved kill never reaches this module, and
with `WarmupPoints` off neither does a warmup kill.

```
Kill → Core computes attributes → Module matches → Claim → Core gates, multiplies, rounds → Points + chat
```

---

## `Count` is same-tick only

It is for **one grenade killing three players**, not a streak. Streaks and timed multi-kills are
core's, which already has eleven tiers and a configurable window.

> [!WARNING]
> **`Count` above 1 cannot be combined with `SuppressCoreAwards`**, and is rejected at load. Core
> asks per kill, so the first two kills of a three-kill run are already paid by the time the third
> arrives, and suppressing only the last would be unpredictable.

---

## What suppression covers

| | Suppressed? |
|---|---|
| `core.kill`, attribute awards, weapon class | Yes |
| Killstreak | **No** — a streak belongs to the round, not this kill |
| `kills` / `deaths` / `assists` counters | **Never** |

A kill matching no combo is unaffected, or an ordinary kill would pay nothing.

> [!WARNING]
> **Do not enable `SuppressCoreAwards` alongside an absolute rating module** such as
> [Ranks_EloPoints](Module-EloPoints). Both would be deciding the same number, and nothing detects
> it. Additive mode is safe with either.

---

## For plugin developers

Publishes `Ranks.CustomCombos.Api.v1`. `Ranks_CustomCombos.Contract.dll` ships in this module's
release zip under `resources/exports/` — reference it with `Private="false"` and do not copy it
next to your plugin.

```csharp
public interface ICustomCombosApi
{
    const string InterfaceKey = "Ranks.CustomCombos.Api.v1";

    Task<IReadOnlyList<ComboStatRow>> GetCombosAsync(ulong steamId);
    Task<ComboStatRow?> GetComboAsync(ulong steamId, string comboKey);
    IReadOnlyList<string> ConfiguredCombos { get; }
}
```

Both async methods include the player's **unflushed** counts, so a figure read here matches what
`!combos` prints. `ConfiguredCombos` is synchronous because it reads the loaded rule set rather
than the database — the only way to render a combo an operator has configured but nobody has landed
yet.

Combo keys are operator-defined, so the set is server-specific: treat an unfamiliar key as ordinary
data, not an error.

---

## Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Nothing is awarded | No combos configured | Copy from `resources/examples/combos.jsonc` |
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| A combo was skipped at load | Unknown attribute, empty `RequiresAll`, zero `Points`, or `Count` with suppression | The log names the combo and the reason |
| Chat shows `noscope_hs` instead of words | No `combo.noscope_hs` translation | Add it to `resources/translations/en.jsonc` |
| A combo never fires | A more specific combo is winning | Check for an overlapping combo with more attributes |
| Points look doubled | Additive mode is intended | Enable `SuppressCoreAwards` to replace instead |

---

## Next steps

- [Points and Events](Points-And-Events) — what core already prices
- [Modules](Modules) — additive vs absolute
