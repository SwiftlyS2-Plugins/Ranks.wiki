# Rank Ladder

`ranks.jsonc` holds the named tiers. A player's rank is the highest entry whose `Points` threshold they meet.

The first tier must start at `0`. Changes apply on save and re-resolve every connected player.

---

## Default file

```jsonc
{
  "Ladder": {
    "Tiers": [
      { "Name": "Grey",       "Tag": "Grey",   "Color": "grey",      "Hex": "#B0C3D9", "Points": 0,     "SkillGroup": 1 },
      { "Name": "Light Blue", "Tag": "LtBlue", "Color": "lightblue", "Hex": "#5E98D9", "Points": 5000,  "SkillGroup": 4 },
      { "Name": "Blue",       "Tag": "Blue",   "Color": "blue",      "Hex": "#4B69FF", "Points": 10000, "SkillGroup": 7 },
      { "Name": "Purple",     "Tag": "Purple", "Color": "purple",    "Hex": "#8847FF", "Points": 15000, "SkillGroup": 10 },
      { "Name": "Pink",       "Tag": "Pink",   "Color": "magenta",   "Hex": "#D32CE6", "Points": 20000, "SkillGroup": 13 },
      { "Name": "Red",        "Tag": "Red",    "Color": "red",       "Hex": "#EB4B4B", "Points": 25000, "SkillGroup": 16 },
      { "Name": "Gold",       "Tag": "Gold",   "Color": "gold",      "Hex": "#CAAB05", "Points": 30000, "SkillGroup": 18 }
    ]
  }
}
```

These are CS2's Premier bands.

---

## Fields

| Field | Description |
|-------|-------------|
| `Name` | Display name, shown in `!rank` and chat |
| `Tag` | Clan tag, when `Scoreboard.Clantags` is on |
| `Color` | Named chat colour for the rank name |
| `Hex` | Menu colour, exposed to other plugins through the API's `GetLadder`. Core's own menus do not use it |
| `Points` | Threshold. A player at or above it holds this tier |
| `SkillGroup` | Engine icon index. Read by `Competitive` and `Wingman` only |

`Custom` mode uses rank ladder **position** instead of `SkillGroup`; `Premier` and `Off` ignore it. See [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons).

---

## Tier count

| Mode | Tiers |
|------|-------|
| `Premier` | 5–8 |
| `Competitive`, `Wingman` | 18 |
| `Custom` | however many icons your addon has |

An 18-entry Competitive rank ladder ships at `resources/examples/ranks-competitive.jsonc`. `Ranks_EloPoints` ships a 10-band one at `resources/examples/ranks-elo.jsonc`.

---

## Pacing

At the shipped point values an average regular earns roughly 190 points/hour, so the default Gold tier at 30 000 is about 158 hours of play. Measure your own server rather than assuming: let it run a week, then look at the spread of `ranks_players.points`.

Points never decay, so a fixed rank ladder saturates as a server ages. Options: re-tune the thresholds, add tiers at the top, or add [Ranks_Prestige](Module-Prestige).
