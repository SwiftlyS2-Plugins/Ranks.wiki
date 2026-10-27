# Modules

A module is a **separate plugin** that attaches to core through its shared interface. Core never
calls module code and keeps no registry of what is installed — the dependency runs one way.

---

## The official modules

| Module | Kind | What it adds |
|--------|------|--------------|
| [Ranks_WeaponStats](Module-WeaponStats) | data | Per-weapon and per-hitbox statistics, with `!weaponstats` |
| [Ranks_EloPoints](Module-EloPoints) | absolute | Faceit-style Elo rating in place of per-kill scoring |
| [Ranks_CustomCombos](Module-CustomCombos) | additive | Operator-defined kill combinations, with `!combos` |
| [Ranks_Prestige](Module-Prestige) | display | Prestige levels as a virtual point deduction, with `!prestige` |

---

## The four kinds

Only **two** of them can conflict.

### Scoring kinds

| Kind | Behaviour |
|------|-----------|
| **additive** | Adds points alongside core's scoring |
| **absolute** | Replaces core's scoring entirely |

An absolute module needs `Rank.UseCoreRankingLogic` set to `false`. Core then awards nothing but
keeps persistence, the ladder, the scoreboard and the commands — it becomes a host.

> [!WARNING]
> **At most one absolute module may run at a time, and core does not police this.** Two of them
> overwrite each other's rating with no error anywhere. Core has no registry of who is scoring and
> deliberately does not acquire one.

### Non-scoring kinds

| Kind | Behaviour |
|------|-----------|
| **data** | Only records. Writes no points |
| **display** | Only changes what the scoreboard shows. Writes no points |

Both compose with anything, including each other and either scoring kind.

### Which combinations are safe

| Combination | Safe? |
|-------------|-------|
| Core + any number of data/display modules | Yes |
| Core + one additive module | Yes |
| Core (`UseCoreRankingLogic: false`) + one absolute module | Yes |
| One absolute + any number of data/display | Yes |
| One absolute + one additive | Yes, but the additive module's points land on the rating |
| **Two absolute modules** | **No** |

---

## Installing a module

Drop it into the same plugins directory as core and restart. It finds core on its own through the
shared-interface handshake, and core runs its migrations.

A module installed **without** core does not fail the server — it reports that it is idle and does
nothing:

```
Ranks_CustomCombos: the Ranks plugin is not present, so this module is idle.
```

> [!NOTE]
> **Install order does not matter.** The handshake re-runs on every plugin load and unload, so a
> module loaded before core still attaches when core arrives.

---

## What a module can do

Through [`IRanksApi`](API-Reference):

- **Read** points, stats, the resolved rank and the leaderboard.
- **Write** points through `AddPoints` / `SetPoints`, which go through core's gates and multipliers.
- **React** to point changes, rank changes, player load and save, purges and maintenance.
- **Veto or amend** an award before it lands, through the cancellable `PointsChanging` event.
- **Claim a kill** before core prices it, through the kill arbiter — adding to core's award or
  replacing it.
- **Override the scoreboard** for one player without touching stored points.
- **Share core's connection** and hand core its own migrations to run.

---

## What a module must not do

| Don't | Why |
|-------|-----|
| Write `Clan`, `CompetitiveRankType` or `CompetitiveRanking` | Core rewrites all three on every apply; you will flicker against it. Use the display overlay |
| Score from `PointsChanging` | Subscriber order across modules is undefined. Call `AddPoints` with your own number |
| Register game-event hooks for scoring | Core already hooks them; two subscribers means double-counting |
| Run its own migration runner | Your tables would miss the operator's prefix and suffix |
| Name a contract type outside one bridge file | On a server without core this fails the **whole host**, not just your module |

That last one is the big one — see [API Integration](API-Integration#2-surviving-without-ranks).

---

## Module configuration

Each module ships its own `config.jsonc` in its own plugin directory, with its own root section.
They do not share a file with core.

| Module | Config section | Has `commands.jsonc` |
|--------|----------------|----------------------|
| `Ranks_WeaponStats` | `WeaponStats` | Yes |
| `Ranks_EloPoints` | `EloPoints` | No — registers no commands |
| `Ranks_CustomCombos` | `Combos` | Yes |
| `Ranks_Prestige` | `Prestige` | Yes |

Some settings deliberately live in **core's** config rather than being duplicated — a rating module
reads `Rank.StartPoints` and `Rank.MinPlayers` from core rather than making you set the same thing
twice.

---

## Writing your own

See [API Integration](API-Integration) for the handshake, the base class, migrations, and the rules
above in detail. The official modules are the reference implementations — each is small enough to
read in one sitting.

---

## Next steps

- [Module-WeaponStats](Module-WeaponStats) · [Module-EloPoints](Module-EloPoints) · [Module-CustomCombos](Module-CustomCombos) · [Module-Prestige](Module-Prestige)
- [API Integration](API-Integration) — build one
- [API Reference](API-Reference) — every member
