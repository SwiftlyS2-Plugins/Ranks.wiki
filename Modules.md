# Modules

A module is a separate plugin that attaches to core through its shared interface. Core never calls module code and keeps no registry of what is installed.

Drop a module into the same plugins directory as core and restart. Install order does not matter — the handshake re-runs on every plugin load and unload. A module installed without core logs a warning and idles.

---

## Official modules

| Module | Kind | Adds |
|--------|------|------|
| [Ranks_WeaponStats](Module-WeaponStats) | data | Per-weapon and per-hitbox statistics, `!weaponstats` |
| [Ranks_EloPoints](Module-EloPoints) | absolute | Faceit-style Elo rating in place of per-kill scoring |
| [Ranks_CustomCombos](Module-CustomCombos) | additive | Operator-defined kill combinations, `!combos` |
| [Ranks_Prestige](Module-Prestige) | display | Prestige levels as a virtual point deduction, `!prestige` |

[Ranks_Importer](https://github.com/shmitzas/PluginDataImporters) is not a module in this sense, and no longer ships with Ranks — it lives in [PluginDataImporters](https://github.com/shmitzas/PluginDataImporters) as a one-shot tool that moves players over from another ranking plugin and is then deleted. It has no kind, awards no points and adds no commands.

---

## Kinds

| Kind | Behaviour |
|------|-----------|
| `additive` | Adds points alongside core's scoring |
| `absolute` | Replaces core's scoring. Needs `Rank.UseCoreRankingLogic: false` |
| `data` | Only records. Writes no points |
| `display` | Only changes what the scoreboard shows. Writes no points |

| Combination | Safe |
|-------------|------|
| Core + any number of data/display modules | Yes |
| Core + one additive module | Yes |
| Core (`UseCoreRankingLogic: false`) + one absolute module | Yes |
| One absolute + any number of data/display | Yes |
| One absolute + one additive | Yes — the additive module's points land on the rating |
| Two absolute modules | **No** |

Core does not police the absolute rule. Two absolute modules overwrite each other's rating with no error.

---

## Capabilities

Through [`IRanksApi`](API-Reference) a module can:

- read points, stats, the resolved rank and the leaderboard
- read the ladder, the rank icon the scoreboard draws for any point total, and an offline player's record
- write points through `AddPoints` / `SetPoints`
- react to point changes, rank changes, player load and save, purges and maintenance
- follow core's seasons: a module stores its figures per season and clears them when a player is reset — see [Seasons](API-Reference#seasons)
- veto or amend an award through `PointsChanging`
- claim a kill before core prices it, through the kill arbiter
- override the scoreboard for one player without touching stored points
- share core's connection and hand core its own migrations

---

## Rules

| Don't | Instead |
|-------|---------|
| Write `Clan`, `CompetitiveRankType` or `CompetitiveRanking` | Use the display overlay |
| Score from `PointsChanging` | Call `AddPoints` with your own number |
| Register game-event hooks for scoring | Core already hooks them |
| Run your own migration runner | Hand the assembly to core |
| Name a contract type outside one bridge file | See [API Integration](API-Integration#2-isolate-the-contract-types) |

---

## Configuration

Each module ships its own `config.jsonc` with its own root section.

| Module | Section | Has `commands.jsonc` |
|--------|---------|----------------------|
| `Ranks_WeaponStats` | `WeaponStats` | Yes |
| `Ranks_EloPoints` | `EloPoints` | No |
| `Ranks_CustomCombos` | `Combos` | Yes |
| `Ranks_Prestige` | `Prestige` | Yes |

Settings that already exist in core's config — `Rank.StartPoints`, `Rank.MinPlayers` and the gates — are read from core rather than duplicated.
