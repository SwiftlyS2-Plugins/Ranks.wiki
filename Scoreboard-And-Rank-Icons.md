# Scoreboard and Rank Icons

Core writes the player's rank into CS2's own scoreboard fields rather than drawing a HUD. Set `Scoreboard.RankMode` in [`config.jsonc`](Configuration#scoreboard).

Rank icons need `FollowCS2ServerGuidelines` set to `false` in SwiftlyS2's [core config](https://swiftlys2.net/docs/resources/core-config#global-settings). The fields are protected schema fields; with the flag on every write throws, so icons never appear and the console fills with exceptions while clan tags and score sync keep working.

Core also writes the scoreboard's wins column from the player's `match_wins`. CS2 derives the icon partly from that value, so leaving it alone makes every player show the same rank.

---

## Revealing everyone's rank

A CS2 client renders only its own rank icon and its friends'. Core broadcasts `ServerRankRevealAll` so every player sees everyone's — CS2 sends that message once per map, which leaves anyone who connects later, or whose client drops it, looking at blank icons for the rest of the map.

There is no matching "hide" message, so re-sending is always safe and the only question is *when*. `Scoreboard.Reveal` holds the triggers, all on by default:

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `OnRoundStart` | bool | `true` | Re-broadcast at the start of every round |
| `OnPlayerJoin` | bool | `true` | Send to a player as they join |
| `OnRankChange` | bool | `true` | Re-broadcast when a player's rank changes |
| `JoinDelaySeconds` | float | `2.0` | Seconds to wait before sending to a joining player (clamped `0`–`30`) |

Round start rather than freeze end: the scoreboard is already open during the freeze, so revealing afterwards makes the icons visibly pop in for anyone looking at it.

This replaces the standalone `Ranks_RevealAllRanks` plugin. Remove it — two plugins sending the same message gains nothing.

---

## Modes

| Mode | Value | Shows | Icon source | Ceiling |
|------|-------|-------|-------------|---------|
| `Off` | `0` | Nothing | — | — |
| `Premier` *(default)* | `1` | The point total as a CS Rating | — | — |
| `Competitive` | `2` | The 18 skill-group icons | Tier's `SkillGroup` + offset | 18 |
| `Wingman` | `3` | The Wingman icons | Tier's `SkillGroup` + offset | 18 |
| `Custom` | `4` | A replacement icon set | Rank ladder position via `CustomRank*` | `CustomRankMax` |

`RankMode` is a number. Any value outside the table logs a warning and falls back to Premier —
including `5`, which is what `Custom` was before the Danger Zone slot at `4` was removed.

`Premier` renders the point total itself, so it suits a coarse rank ladder. The icon modes replace the number with one of a fixed set, so they want a rank ladder with one tier per icon — 18 for Competitive and Wingman.

An unrecognised rank type renders nothing at all, with no error.

---

## Custom mode

Maps your rank ladder onto icon numbers you supply. Icons come from a Workshop addon; inside its VPK each one is a `skillgroup<number>.vsvg` under `panorama/images/icons/skillgroups/`, and those numbers are what you configure.

![skillgroup icons inside a workshop addon VPK, numbered 26283401 upward](custom-rank-icons.png)

Clients only render these icons if they have the addon, so your server must make them download it.

| Setting | Default | Description |
|---------|---------|-------------|
| `CustomRankBase` | `0` | Icon number the lowest tier maps to; every tier above counts up by one |
| `CustomRankMax` | `18` | **Rank ladder position** past which every higher tier shares one icon |
| `CustomRankMargin` | `0` | Subtracted from every mapped number |

`CustomRankMax` is a rank ladder position, not an icon number. Keep it at or above your tier count.

```
position = the tier's 1-based position in ranks.jsonc
icon     = max(0, position > CustomRankMax
                    ? CustomRankBase + CustomRankMax - CustomRankMargin
                    : CustomRankBase + (position - CustomRankMargin - 1))
```

### Example

The addon above ships `skillgroup26283401` through `skillgroup26283500`, so the lowest tier points at `26283401` and there is room for 100 tiers.

```jsonc
{
  "Ranks": {
    "Scoreboard": {
      "RankMode": 4,
      "CustomRankBase": 26283401,
      "CustomRankMax": 100,
      "CustomRankMargin": 0
    }
  }
}
```

| Tier in `ranks.jsonc` | Icon |
|-----------------------|------|
| 1st (lowest) | `skillgroup26283401` |
| 2nd | `skillgroup26283402` |
| 18th | `skillgroup26283418` |
| 100th | `skillgroup26283500` |

`SkillGroup` is ignored in Custom mode. `CustomRankBase` moves where the set starts; `CustomRankMargin` skips rank ladder positions before the first icon is used, so `2` makes tiers 1 and 2 share the lowest icon.

---

## Clan tags

With `Scoreboard.Clantags` on, core writes the tier's `Tag` into the clan-tag field, on change only. `GetDesiredClanTag` exposes the value core intends to write, for a tag-arbiter plugin.

If another plugin also writes the clan tag, the last writer wins and the tag flickers.

---

## Per-player overrides

A module can override the displayed points, the mode and a tag prefix for one player without touching stored points. Core resolves the tier from the displayed value, so the number, the icon and the tag move together. See [API Reference](API-Reference#display-overrides) and [Ranks_Prestige](Module-Prestige).
