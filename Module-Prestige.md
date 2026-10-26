# Ranks_Prestige

Prestige levels, as a **virtual point deduction**. The scoreboard restarts at zero each prestige
while the stored total keeps climbing.

**Kind: display** — it awards no points and writes nothing to the database. It composes with any
scoring module.

---

## What a player sees

A player on 85 000 points, with prestige 2 opening at 80 000:

| Surface | Shows |
|---------|-------|
| Scoreboard number | `5 000` |
| Rank icon | the tier for 5 000 |
| Clan tag | `[P2] ` + the tier for 5 000 |
| `!rank` | **85 000** — the real total |
| `!top` | ranked by **85 000** |
| Database | `85 000` |

> [!NOTE]
> **Nothing is deducted from the player's real total.** Points, stats and the database row are
> untouched. Only the scoreboard changes.

---

## Why this exists

Points never decay, so a fixed ladder saturates — see [Rank Ladder](Rank-Ladder#ladders-saturate).

The usual fixes demote people. This one does not: the real total still goes up every round, the
ladder is climbable again, and the prestige number records that it has been climbed before.

---

## Requirements

- `Ranks` core installed and loaded

No database connection and no tables — the level is derived from points core already stores.

---

## Installation

1. Drop the module into your plugins directory alongside `Ranks`.
2. Start the server once. `config.jsonc` and `commands.jsonc` are created.
3. **Edit the thresholds to match your scoring pace.** The shipped values assume 40 000 points is a
   long grind; on your server it may be a weekend or a year.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!prestige` | `!myprestige` | None | Your prestige level and points to the next one |

---

## Configuration

Config file: `addons/swiftlys2/plugins/Ranks_Prestige/config.jsonc`

<details open>
<summary>Default <code>config.jsonc</code></summary>

```jsonc
{
  "Prestige": {
    "Enabled": true,
    "TagPrefix": "[P{0}] ",
    "Levels": [
      { "Level": 1, "MinimumPoints": 40000, "RankMode": "" },
      { "Level": 2, "MinimumPoints": 80000, "RankMode": "" },
      { "Level": 3, "MinimumPoints": 120000, "RankMode": "" },
      { "Level": 4, "MinimumPoints": 160000, "RankMode": "" },
      { "Level": 5, "MinimumPoints": 200000, "RankMode": "" }
    ],
    "DetailedLogging": false
  }
}
```

</details>

<details open>
<summary>Default <code>commands.jsonc</code></summary>

```jsonc
{
  "Commands": {
    "All": {
      "prestige": { "Command": "prestige", "Aliases": [ "myprestige" ], "Permission": "" }
    }
  }
}
```

</details>

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Enabled` | bool | `true` | Turns the module off without uninstalling it; clears every overlay |
| `TagPrefix` | string | `"[P{0}] "` | Prepended to core's clan tag, `{0}` being the level. Empty writes no prefix |
| `Levels` | array | 5 levels | The prestige steps |
| `Levels[].Level` | int | — | The number shown to the player. Must be above zero |
| `Levels[].MinimumPoints` | int | — | Stored points this level opens at, **and** the amount deducted |
| `Levels[].RankMode` | string | `""` | `Premier`, `Competitive`, `Wingman`, `DangerZone` or `Custom`. Empty keeps core's mode |
| `DetailedLogging` | bool | `false` | Narrates expected flow |

---

## `MinimumPoints` is both the threshold and the deduction

That one fact is what makes the visible ladder restart.

A player on 85 000 points, with prestige 2 opening at 80 000, is shown `85 000 − 80 000 = 5 000` —
back at the bottom of core's ladder, with the icon and clan tag to match.

Set the thresholds evenly if each prestige should cost the same. The module does not require it, and
uneven steps work fine.

### Sizing them

Take the point total of your top tier and use it as the prestige step. A ladder topping out at
30 000 wants a first prestige somewhere near it, not at 200 000 — otherwise the player hits the top
tier and then grinds a long way with nothing to show for it.

> [!WARNING]
> **Changing a threshold on a live server moves players immediately.** The level is derived from
> current points rather than stored on redemption, so lowering one promotes and visibly resets
> players, and raising one demotes them. Deliberate, announced changes only.

---

## Per-level scoreboard modes

A level can switch which icon set the scoreboard draws, so prestige is visible at a glance rather
than only in the tag.

<details open>
<summary>Progressing through scoreboard modes</summary>

```jsonc
{
  "Prestige": {
    "Levels": [
      { "Level": 1, "MinimumPoints": 40000,  "RankMode": "" },
      { "Level": 2, "MinimumPoints": 80000,  "RankMode": "Competitive" },
      { "Level": 3, "MinimumPoints": 120000, "RankMode": "Wingman" },
      { "Level": 4, "MinimumPoints": 160000, "RankMode": "DangerZone" },
      { "Level": 5, "MinimumPoints": 200000, "RankMode": "Custom" }
    ]
  }
}
```

</details>

An empty `RankMode` keeps core's configured mode, so level 1 above stays on whatever
`Scoreboard.RankMode` is set to. `Custom` additionally reads core's `Scoreboard.CustomRankBase` /
`CustomRankMax` / `CustomRankMargin` — see
[Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons#custom-mode-shipping-your-own-icon-set).

> [!NOTE]
> **An unrecognised mode name falls back to core's mode rather than blanking the scoreboard.** A
> typo costs the per-level flourish, not the icon.

---

## How it works

**The module never draws anything.** It tells core what to display, and core draws it.

On player load and after every points change, it asks core for the stored total, finds the highest
level whose `MinimumPoints` the player reaches, and subtracts that threshold. The result goes to
core as a display overlay — displayed points, an optional scoreboard mode, and the tag prefix.

```
Points change → resolve level → displayed = points − threshold → core draws tier, icon, tag
```

Core resolves the ladder tier from the **displayed** total, which is what keeps the number, the rank
icon and the clan tag consistent with one another. Core also skips the write when nothing changed,
so a kill that does not move a player between levels costs a comparison.

> [!WARNING]
> **This is why a display module must never write `Clan`, `CompetitiveRankType` or
> `CompetitiveRanking` itself.** Core rewrites all three on every apply, so a module fighting it
> produces flicker. The overlay is the supported route — see [API Reference](API-Reference#display-overrides).

### Key mechanics

- The level is **derived, never stored** — nothing to migrate, nothing to get out of sync.
- Below the first threshold the overlay is cleared, so an unpromoted player is drawn exactly as core
  would draw them.
- Overlays are **session-scoped**: they vanish on disconnect and on unload, so a reset prestige
  cannot leak into another player's session on the same slot.
- Config reloads re-resolve everyone present immediately.

---

## Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Nobody reaches a prestige | Thresholds far above your scoring pace | Lower `MinimumPoints`; check `!rank` for real totals |
| The tag shows `[P{0}]` literally | `TagPrefix` lost its `{0}` placeholder | Restore `{0}` |
| No tag prefix appears | Core's `Scoreboard.Clantags` is `false` | Core owns the tag; enable it there |
| The scoreboard mode never changes | `Levels[].RankMode` empty or misspelled | Use an exact name |
| A level was dropped at startup | Duplicate `MinimumPoints`, or a value at or below zero | The log names the reason |
| `!rank` disagrees with the scoreboard | Working as designed | `!rank` is the real total; the scoreboard is the prestige view |

---

## Next steps

- [Rank Ladder](Rank-Ladder#ladders-saturate) — the problem this solves
- [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons) — the modes a level can switch to
- [API Reference](API-Reference#display-overrides) — the overlay API
