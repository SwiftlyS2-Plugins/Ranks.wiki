# Features

What core does on its own, before any module is installed.

---

## Points and ranks

- A **configurable ladder** of named tiers, each with a threshold, colour and clan tag.
- **44 priced events** — kills, deaths, assists, headshots, no-scopes, wallbangs, bomb and hostage
  objectives, round and match results, plus eleven killstreak tiers. Every value is yours to set,
  and `0` disables an event's award without disabling its stat counter.
- **Dynamic scaling** so beating a stronger player is worth more than farming a weaker one, bounded
  by a configurable floor and ceiling.
- **A VIP multiplier**, applied to core's own awards for holders of a configurable permission flag.

See [Points and Events](Points-And-Events) and [Rank Ladder](Rank-Ladder).

## Gameplay statistics

Nine counters per player, kept alongside points and queryable through the API:

`kills` · `deaths` · `assists` · `round_wins` · `round_losses` · `match_wins` · `match_losses` ·
`bombs_planted` · `bombs_defused`

Counters and points are deliberately separate. A disabled event, or a gate that refuses an award,
still records what happened — **points are a judgement, counters are facts**. The two exceptions are
warmup and bot involvement, which discard the event entirely; see
[Points and Events](Points-And-Events#gates).

## Native scoreboard ranks

Core writes the player's rank into CS2's own scoreboard fields rather than drawing a HUD:

- **Premier** — the point total itself, coloured by CS2's bands.
- **Competitive**, **Wingman**, **Danger Zone** — the engine's skill-group icons, chosen per tier.
- **Custom** — ladder position mapped onto a **replacement icon set** shipped as a Workshop addon.

Plus rank clan tags, which core composes so plugins do not fight over the field.

See [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons).

## Multi-server friendly

- One connection shared by core and every module.
- **Table prefixes and suffixes**, so several servers can share one database with either separate
  or pooled ladders.
- Records are authoritative in memory and written as absolute values, so a crash costs at most one
  save interval rather than corrupting a total.

See [Database](Database).

## Live configuration reload

Every config file is watched. Save it and the change applies — no restart, no map change. Two
things are restart-only: command **names**, which need the old registration dropped, and the table
prefix and suffix, which point the server at a different table set and migrate nothing.

## Player preferences

Players control their own chat noise with `!togglepointmsg`, and the preference is stored per
player rather than per session. `!settings` opens a menu for the rest.

## Maintenance

- **Purge** inactive players after a configurable number of days.
- **Scheduled maintenance** on an interval, which modules can hook so they sweep their own tables
  in the same pass.
- Both are off by default.

## Module API

Core publishes `IRanksApi` as a SwiftlyS2 shared interface. A module can:

- read points, stats and the resolved rank;
- subscribe to point and rank changes, including a **cancellable** pre-award event;
- **replace core's scoring entirely** and keep everything else;
- claim a kill before core prices it, through the kill arbiter;
- **override what the scoreboard shows** for one player without touching stored points;
- share core's database connection and hand core its own migrations to run.

See [API Integration](API-Integration) and [API Reference](API-Reference).

---

## What core deliberately does not do

Knowing the boundaries saves you looking for settings that do not exist.

| Not included | Why, and where it lives instead |
|---|---|
| Per-weapon or hitbox statistics | A module owns that data — [Ranks_WeaponStats](Module-WeaponStats) |
| Rating from match outcome | Replaces core's scoring — [Ranks_EloPoints](Module-EloPoints) |
| Combined-attribute kill rewards | Operator-defined, so a module — [Ranks_CustomCombos](Module-CustomCombos) |
| Prestige / seasonal resets | A display concern — [Ranks_Prestige](Module-Prestige) |
| Playtime rewards | Core prices **actions**, not occupying a slot |
| A custom rank HUD | Core writes the engine's own scoreboard fields; a HUD is a separate plugin's job |
| Clan-tag arbitration | Core exposes its intended tag through the API so a dedicated arbiter can compose it |

---

## Next steps

- [Installation](Installation) — get it running
- [Configuration](Configuration) — every setting explained
- [Modules](Modules) — what you can add on top
