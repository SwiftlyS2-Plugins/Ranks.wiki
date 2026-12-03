# Modules

Modules are separate plugins that add to Ranks. Unzip one into the same `addons/swiftlys2/plugins/` folder as Ranks and restart; order doesn't matter. Without Ranks, a module logs a warning and does nothing.

---

## Official modules

| Module | Kind | Adds |
|--------|------|------|
| [Ranks_WeaponStats](Module-WeaponStats) | data | Per-weapon and per-hitbox stats, `!weaponstats` |
| [Ranks_EloPoints](Module-EloPoints) | absolute | Elo rating instead of per-kill points |
| [Ranks_CustomCombos](Module-CustomCombos) | additive | Your own kill combos, `!combos` |
| [Ranks_Prestige](Module-Prestige) | display | Prestige levels, `!prestige` |

[Ranks_Importer](https://github.com/SwiftlyS2-Plugins/PluginDataImporters) is a separate one-time import tool, not a module.

---

## Kinds

| Kind | Does |
|------|------|
| `additive` | Adds points on top of core's |
| `absolute` | Replaces core's scoring, and switches core's own off while it runs — Ranks 1.5.0+ |
| `data` | Records stats only |
| `display` | Changes only what the scoreboard shows |

| Combination | OK |
|-------------|----|
| Core + any data and display modules | Yes |
| Core + one additive module | Yes |
| One absolute module + any data and display modules | Yes |
| One absolute + one additive module | Yes, but the additive points don't last — the absolute module owns every player's points |
| Two absolute modules | **No** — they overwrite each other; the log names both |

---

## Configuration

Each module has its own files in `addons/swiftlys2/configs/plugins/<module>/`, such as `addons/swiftlys2/configs/plugins/Ranks_Prestige/config.jsonc`.

| Module | Root section | Has `commands.jsonc` |
|--------|--------------|----------------------|
| `Ranks_WeaponStats` | `WeaponStats` | Yes |
| `Ranks_EloPoints` | `EloPoints` | No |
| `Ranks_CustomCombos` | `Combos` | Yes |
| `Ranks_Prestige` | `Prestige` | Yes |

Shared settings — `Rank.MinPlayers`, `Rank.WarmupPoints`, `Rank.BotsEnabled`, `Rank.StartPoints` and seasons — come from core's config.

Writing your own module: [API Integration](API-Integration).
