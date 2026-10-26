# Rank Ladder

`ranks.jsonc` is the ladder: the named tiers a player climbs. A player's rank is the **highest**
entry whose `Points` threshold they meet.

---

## Default file

<details open>
<summary>Default <code>ranks.jsonc</code></summary>

```jsonc
{
  "Ladder": {
    "Tiers": [
      { "Name": "Grey", "Tag": "Grey", "Color": "grey", "Hex": "#B0C3D9", "Points": 0, "SkillGroup": 1 },
      { "Name": "Light Blue", "Tag": "LtBlue", "Color": "lightblue", "Hex": "#5E98D9", "Points": 5000, "SkillGroup": 4 },
      { "Name": "Blue", "Tag": "Blue", "Color": "blue", "Hex": "#4B69FF", "Points": 10000, "SkillGroup": 7 },
      { "Name": "Purple", "Tag": "Purple", "Color": "purple", "Hex": "#8847FF", "Points": 15000, "SkillGroup": 10 },
      { "Name": "Pink", "Tag": "Pink", "Color": "magenta", "Hex": "#D32CE6", "Points": 20000, "SkillGroup": 13 },
      { "Name": "Red", "Tag": "Red", "Color": "red", "Hex": "#EB4B4B", "Points": 25000, "SkillGroup": 16 },
      { "Name": "Gold", "Tag": "Gold", "Color": "gold", "Hex": "#CAAB05", "Points": 30000, "SkillGroup": 18 }
    ]
  }
}
```

</details>

These are **CS2's own Premier bands verbatim**, so a player who knows Premier already knows this
ladder.

---

## The six fields

| Field | Used for |
|-------|----------|
| `Name` | The rank's display name, in `!rank` and chat |
| `Tag` | The clan tag, when `Scoreboard.Clantags` is on |
| `Color` | Named chat colour for the rank's name |
| `Hex` | Hex colour, for surfaces that take one |
| `Points` | The threshold. A player at or above it holds this tier |
| `SkillGroup` | Which engine icon to draw, in the per-tier icon modes |

> [!WARNING]
> **The first tier must start at `0`.** A player below the lowest threshold would otherwise have no
> rank at all.

---

## `SkillGroup` only matters in some modes

| Mode | Reads `SkillGroup`? |
|------|---------------------|
| `Premier` *(default)* | No — renders the point total itself |
| `Competitive`, `Wingman`, `DangerZone` | **Yes** |
| `Custom` | No — uses ladder **position** instead |
| `Off` | No |

Tiers keep a `SkillGroup` in every mode so switching `RankMode` works without re-authoring the
file. See [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons).

Note the shipped ladder spreads seven tiers across the 18 indices (1, 4, 7, 10, 13, 16, 18) rather
than using 1–7, so the icons stay visually distinct.

---

## How many tiers?

**Seven coarse bands work in Premier** because the number is the progress bar and the colour is the
tier. The player sees movement every round.

**The icon modes need more.** They replace the number with an icon, so seven tiers means seven
pieces of information and nothing in between. An 18-entry Competitive ladder ships at
`resources/examples/ranks-competitive.jsonc`.

| Your mode | Suggested tiers |
|-----------|-----------------|
| Premier | 5–8 |
| Competitive / Wingman | 18 |
| Danger Zone | up to 15 |
| Custom | however many images your addon has |

---

## Pacing the thresholds

At the shipped point values an average regular earns roughly **190 points per hour**, so the
default Gold tier at 30 000 is about **158 hours** of play.

Work backwards from that. Decide how long the climb should take, multiply by your server's
points-per-hour, and spread the tiers across it.

Your actual rate depends heavily on `points.jsonc` and on server activity, so measure rather than
assume: let it run a week, then look at the spread of `ranks_players.points`.

---

## Ladders saturate

> [!WARNING]
> **Points never decay, so any fixed ladder saturates as a server ages.** Given long enough, every
> regular sits above the top threshold and the upper bands stop distinguishing anyone.

There is no automatic fix, and that is deliberate — re-tuning demotes players who have not lost a
single point, so it has to be a decision rather than routine maintenance.

Three options when it happens:

1. **Re-tune the thresholds.** Honest, and visibly demotes people. Announce it first.
2. **Add tiers at the top.** Nobody is demoted; the ladder just grows. Usually the gentlest.
3. **Add prestige.** [Ranks_Prestige](Module-Prestige) restarts the *visible* ladder at zero while
   the real total keeps climbing, so nobody loses anything.

---

## Editing a live ladder

The file reloads on save. Changes apply immediately, and a player's tier is recomputed from their
existing points on the next scoreboard refresh — no restart, no recalculation pass.

Because tiers are derived from points rather than stored, **moving a threshold moves everyone
across it instantly**, in both directions.

---

## Example: an 18-tier Competitive ladder

Switching to the icon modes means pairing a finer ladder with the mode:

```jsonc
{
  "Ranks": {
    "Scoreboard": { "RankMode": "Competitive" }
  }
}
```

then loading the 18-entry ladder from `resources/examples/ranks-competitive.jsonc` as your
`ranks.jsonc`. Its tiers map 1:1 onto the 18 skill groups.

---

## Next steps

- [Points and Events](Points-And-Events) — what feeds the thresholds
- [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons) — how tiers are drawn
- [Module-Prestige](Module-Prestige) — a ladder that restarts without losing progress
