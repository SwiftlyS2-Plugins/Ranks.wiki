# Scoreboard and Rank Icons

Core writes a player's rank into **CS2's own scoreboard fields** rather than drawing a HUD. This
page covers the five display modes, and walks through shipping your own skill-group icon set.

---

## How it works

Two networked fields on `CCSPlayerController` drive the whole thing:

| Field | Carries |
|-------|---------|
| `CompetitiveRankType` | Which display mode the client should render |
| `CompetitiveRanking` | The value — a point total in Premier, an icon index everywhere else |

Core writes both, then fires their update notifiers. It writes **on change**, not on a tick, so it
never fights another plugin for the fields and never floods clients with identical values.

> [!CAUTION]
> **Both fields are protected schema fields, so rank icons need
> `FollowCS2ServerGuidelines` set to `false` in SwiftlyS2's
> [core config](https://swiftlys2.net/docs/resources/core-config#global-settings).**
>
> While that flag is on — and it is **on by default** — writing a protected field throws. Core
> catches it and logs a warning, so the symptom is not an error page: rank icons simply never
> appear, while clan tags and score sync keep working because they are written first. One warning
> per scoreboard update is the only clue.

> [!WARNING]
> **An unrecognised rank type renders nothing at all, with no error.** CS2 does not complain, the
> scoreboard is simply blank where the rank should be, and it looks exactly like the feature being
> switched off. If icons vanish, suspect the mode before anything else.

---

## The five modes

Set `Scoreboard.RankMode` in [`config.jsonc`](Configuration#scoreboard).

| Mode | Shows | Icon source | Ceiling |
|------|-------|-------------|---------|
| `Off` | Nothing | — | — |
| `Premier` *(default)* | The point total as a CS Rating, coloured by CS2's bands | — | — |
| `Competitive` | The 18 skill-group icons | Tier's `SkillGroup` + offset | 18 |
| `Wingman` | The Wingman icons | Tier's `SkillGroup` + offset | 18 |
| `DangerZone` | The Danger Zone icons | Tier's `SkillGroup` + offset | **15** |
| `Custom` | A replacement icon set | **Ladder position** via `CustomRank*` | `CustomRankMax` |

### Premier is the default, and it suits a coarse ladder

Premier renders `CompetitiveRanking` as the number itself and colours it by CS2's own bands. That
is what makes a seven-tier ladder legible: **the colour is the tier, the number is the progress
bar**. A player sees movement every round instead of an icon that changes twice a season.

### The icon modes need a finer ladder

Competitive, Wingman and Danger Zone replace the number with an icon. Switching to one of them
without also switching to a finer-grained ladder leaves seven icons and no number — less
information than you started with.

An 18-entry ladder ships at `resources/examples/ranks-competitive.jsonc` for exactly this.

> [!NOTE]
> **Danger Zone has fewer icons than the others.** Core clamps it to 15 rather than 18, so the top
> three tiers of an 18-entry ladder share the same icon in that mode.

---

## Per-tier icons: `SkillGroup`

In Competitive, Wingman and Danger Zone, **each ladder tier carries its own `SkillGroup` index**
in [`ranks.jsonc`](Rank-Ladder):

```jsonc
{ "Name": "Blue", "Tag": "Blue", "Color": "blue", "Hex": "#4B69FF", "Points": 10000, "SkillGroup": 7 }
```

Two consequences worth knowing:

- An 18-tier ladder **need not** map 1:1 onto the 18 skill groups. Several tiers may deliberately
  share an icon.
- A ladder shorter than 18 tiers is fine. The shipped seven-tier ladder spreads its tiers across
  the range (1, 4, 7, 10, 13, 16, 18) so the icons stay visually distinct.

`Scoreboard.SkillGroupOffset` shifts every resolved index, and the result is clamped **after** the
shift. It exists for replacement icon sets whose indices do not start at 1.

---

## Custom mode: shipping your own icon set

Modes `Premier` through `DangerZone` reuse Valve's own icons. `Custom` instead maps your ladder
onto icon numbers **you** supply, which is how you get rank images that are not Valve's. It keys
off each tier's **ladder position** rather than its `SkillGroup`.

> [!NOTE]
> **This reproduces K4-LevelRanks' `RankMode 0` exactly**, down to the setting names, so an
> existing icon addon and its numbers port across unchanged.

### The icons come from a Workshop addon

Inside the addon's VPK each icon is a `skillgroup<number>.vsvg` under
`panorama/images/icons/skillgroups/`, and **those numbers are what you configure here** — so open
the addon and look at them before filling anything in:

![skillgroup icons inside a workshop addon VPK, numbered 26283401 upward](custom-rank-icons.png)

> [!WARNING]
> **Clients only render these icons if they have the addon**, so it has to be one your server makes
> them download. Without it they see no rank icon at all.

### The three settings

| Setting | Default | Meaning |
|---------|---------|---------|
| `CustomRankBase` | `0` | The icon number your **lowest** tier maps to; every tier above it counts up by one |
| `CustomRankMax` | `18` | **Ladder position** past which every higher tier shares one icon |
| `CustomRankMargin` | `0` | Subtracted from every mapped number. Leave at `0` unless you want to start part-way into the range |

> [!WARNING]
> **`CustomRankMax` is a ladder position, not an icon number.** Tiers beyond it all collapse onto a
> single icon, so keep it at or above however many tiers you actually define.

### The formula

```
position  = the tier's 1-based position in ranks.jsonc
icon      = max(0, position > CustomRankMax
                     ? CustomRankBase + CustomRankMax - CustomRankMargin
                     : CustomRankBase + (position - CustomRankMargin - 1))
```

---

## Walkthrough: a real addon

The addon pictured above ships `skillgroup26283401` through `skillgroup26283500`, so the lowest
tier points at `26283401` and there is room for 100 tiers.

**1. Read the numbers off the addon.** Open the VPK and look under
`panorama/images/icons/skillgroups/`. The lowest file name is your `CustomRankBase`; the count of
files is how many tiers you can have.

**2. Point core at that range.**

```jsonc
{
  "Ranks": {
    "Scoreboard": {
      "RankMode": "Custom",
      "CustomRankBase": 26283401,
      "CustomRankMax": 100,
      "CustomRankMargin": 0
    }
  }
}
```

`CustomRankMax: 100` matches the 100 icons the addon provides.

**3. Build the ladder.** From that base it simply counts up the tiers in `ranks.jsonc`:

| Tier in `ranks.jsonc` | Icon used |
|-----------------------|-----------|
| 1st (lowest) | `skillgroup26283401` |
| 2nd | `skillgroup26283402` |
| 18th | `skillgroup26283418` |
| 100th | `skillgroup26283500` |

`SkillGroup` is ignored in Custom mode, so leave each tier's value at whatever it is.

**4. Save.** Config reloads live, so saving `config.jsonc` is enough — no restart.

### Starting part-way into a set

Two settings shift the mapping, and they move in opposite directions:

- **`CustomRankBase`** moves where the set *starts*. If your images begin at `26283406` because the
  first five slots hold something else, set that as the base — tier 1 then uses `26283406`.
- **`CustomRankMargin`** skips ladder positions *before* the first icon is used. Set it to `2` and
  tiers 1 and 2 both resolve at or below `0`, clamping onto the lowest icon, while tier 3 lands on
  `Base`. That is how you give your bottom tiers a shared "unranked" image.

### Checking your mapping

Turn on `General.DetailedLogging` and watch a player's rank resolve, or work it out with the
formula above — the arithmetic is deliberately simple enough to do by hand.

> [!WARNING]
> **Core cannot see your Workshop addon.** It writes a number; whether an image exists at that
> number is entirely up to the addon. A number past the end of your set renders whatever CS2 falls
> back to, usually nothing. `CustomRankMax` is how you stop that happening.

---

## Clan tags

With `Scoreboard.Clantags` on, core writes the tier's `Tag` into the clan-tag field.

Core writes it **on change only**, and exposes the value it intends to write through
[`GetDesiredClanTag`](API-Reference#player-data) so a dedicated tag-arbiter plugin can compose
it with other sources.

> [!WARNING]
> **Several plugins commonly write the clan tag with no arbitration.** If another plugin on your
> server also writes it, the last writer wins and the tag flickers. The fix is not to make both
> write faster — it is to have one of them own the field and ask core what it wanted via the API.

A module that needs to decorate the tag — a prestige prefix, say — should **not** write the field
itself. It passes a prefix through the display overlay and core composes the result. See
[Ranks_Prestige](Module-Prestige).

---

## Per-player overrides

A module can override what the scoreboard shows for **one** player without touching stored points:
the displayed total, the mode it is drawn in, and a clan-tag prefix.

Core resolves the ladder tier from the **displayed** value, so the number, the icon and the tag all
move together.

This is how [Ranks_Prestige](Module-Prestige) works, and it is available to any module — see
[API Reference](API-Reference#display-overrides).

---

## Next steps

- [Rank Ladder](Rank-Ladder) — build the tiers the icons map onto
- [Configuration](Configuration#scoreboard) — the settings table
- [Module-Prestige](Module-Prestige) — per-player display overrides in practice
