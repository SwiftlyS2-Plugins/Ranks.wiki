# Rank Ladder

`ranks.jsonc` (in `addons/swiftlys2/configs/plugins/Ranks/`) lists the ranks. A player holds the highest rank whose `Points` they have reached.

- The lowest rank must have `Points: 0`.
- Ranks are sorted by `Points`; file order doesn't matter.
- Changes apply on save.

---

## Default file

```jsonc
{
  "Ladder": {
    "Tiers": [
      {
        "Name": "Grey",
        "Tag": "Grey",
        "Color": "grey",
        "Hex": "#B0C3D9",
        "Points": 0,
        "SkillGroup": 1
      },
      {
        "Name": "Light Blue",
        "Tag": "LtBlue",
        "Color": "lightblue",
        "Hex": "#5E98D9",
        "Points": 5000,
        "SkillGroup": 4
      },
      {
        "Name": "Blue",
        "Tag": "Blue",
        "Color": "blue",
        "Hex": "#4B69FF",
        "Points": 10000,
        "SkillGroup": 7
      },
      {
        "Name": "Purple",
        "Tag": "Purple",
        "Color": "purple",
        "Hex": "#8847FF",
        "Points": 15000,
        "SkillGroup": 10
      },
      {
        "Name": "Pink",
        "Tag": "Pink",
        "Color": "magenta",
        "Hex": "#D32CE6",
        "Points": 20000,
        "SkillGroup": 13
      },
      {
        "Name": "Red",
        "Tag": "Red",
        "Color": "red",
        "Hex": "#EB4B4B",
        "Points": 25000,
        "SkillGroup": 16
      },
      {
        "Name": "Gold",
        "Tag": "Gold",
        "Color": "gold",
        "Hex": "#CAAB05",
        "Points": 30000,
        "SkillGroup": 18
      }
    ]
  }
}
```

CS2's Premier colour bands. At default point values a regular earns about 190 points an hour, so Gold takes about 158 hours.

---

## Fields

| Field | Description |
|-------|-------------|
| `Name` | Rank name. Required |
| `Tag` | Clan tag, with `Scoreboard.Clantags` on |
| `Color` | Chat colour of the name |
| `Hex` | Colour for other plugins, through the API |
| `Points` | Points needed |
| `SkillGroup` | Icon number in Competitive and Wingman modes |

---

## How many ranks

| `Scoreboard.RankMode` | Ranks |
|-----------------------|-------|
| Premier | Any; 5–8 suit it |
| Competitive, Wingman | 18, one per icon |
| Custom | One per icon in your set |

Ready-made ladders, in each plugin's `resources/examples/` folder:

| File | Plugin | For |
|------|--------|-----|
| `ranks-competitive.jsonc` | Ranks | 18 ranks for Competitive or Wingman |
| `ranks-elo.jsonc` | [Ranks_EloPoints](Module-EloPoints) | Elo ratings |

Copy one over `ranks.jsonc` to use it.
