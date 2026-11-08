# Scoreboard and Rank Icons

Ranks shows each player's rank on CS2's scoreboard. Choose how with `Scoreboard.RankMode` in [`config.jsonc`](Configuration#scoreboard).

Rank icons need `FollowCS2ServerGuidelines` set to `false` in SwiftlyS2's [core config](https://swiftlys2.net/docs/resources/core-config#global-settings). With it on, no icons show and the console fills with errors.

---

## Modes

| `RankMode` | Mode | Shows | Ranks needed |
|------------|------|-------|--------------|
| `0` | Off | Nothing | — |
| `1` | Premier *(default)* | Points as a CS Rating | Any |
| `2` | Competitive | Each rank's `SkillGroup` icon | 18 |
| `3` | Wingman | Each rank's `SkillGroup` icon, Wingman set | 18 |
| `4` | Custom | Your own icon set | One per icon |

Any other value falls back to Premier with a warning — including `5`, the old Custom.

---

## Revealing everyone's rank

Every player sees everyone's rank icon, not only their own and their friends'. Triggers: [`Scoreboard.Reveal`](Configuration#scoreboardreveal).

Remove the old `Ranks_RevealAllRanks` plugin if you have it.

---

## Custom mode

Uses icons from a Workshop addon. In its VPK each icon is `panorama/images/icons/skillgroups/skillgroup<number>.vsvg`; you configure those numbers. Your server must make clients download the addon.

![skillgroup icons inside a workshop addon VPK, numbered 26283401 upward](custom-rank-icons.png)

| Setting | Default | Description |
|---------|---------|-------------|
| `CustomRankBase` | `0` | Icon number of the lowest rank |
| `CustomRankMax` | `18` | Rank position after which the icon stops changing. Keep it at or above your rank count |
| `CustomRankMargin` | `0` | Rank positions skipped before the first icon |
| `CustomRankStep` | `1` | Icon numbers between ranks |

`SkillGroup` and `SkillGroupOffset` are ignored in Custom mode.

### Example

An addon with icons `skillgroup26283401` to `skillgroup26283500`:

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

| Rank in `ranks.jsonc` | Icon |
|-----------------------|------|
| 1st (lowest) | `skillgroup26283401` |
| 2nd | `skillgroup26283402` |
| 18th | `skillgroup26283418` |
| 100th | `skillgroup26283500` |

### Spacing tiers apart

`CustomRankStep: 10` uses every tenth icon — 10 ranks on icons 1, 11, 21 … 91 of the set:

```jsonc
{
  "Ranks": {
    "Scoreboard": {
      "RankMode": 4,
      "CustomRankBase": 26283401,
      "CustomRankMax": 100,
      "CustomRankMargin": 0,
      "CustomRankStep": 10
    }
  }
}
```

| Rank in `ranks.jsonc` | Icon |
|-----------------------|------|
| 1st (lowest) | `skillgroup26283401` |
| 2nd | `skillgroup26283411` |
| 3rd | `skillgroup26283421` |
| 10th | `skillgroup26283491` |

---

## Clan tags

`Scoreboard.Clantags: true` writes each rank's `Tag` as the player's clan tag. Another plugin writing clan tags makes them flicker.

---

## Score column

`Scoreboard.ScoreSync: true` shows points in the score column.

---

## Per-player overrides

Modules such as [Ranks_Prestige](Module-Prestige) can change one player's scoreboard rank without changing their points. See [API Reference](API-Reference#display-overrides).
