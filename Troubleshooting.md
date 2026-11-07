# Troubleshooting

Module-specific problems are on each module's page. `General.DetailedLogging` narrates the expected flow; warnings and errors print regardless.

---

## Startup

| Problem | Cause | Solution |
|---------|-------|----------|
| Plugin does not load | Wrong SwiftlyS2 version | Check the server log for a load error |
| Startup aborts on the connection | `Database.Connection` names no entry in `configs/database.jsonc` | Fix the name. Core refuses to start rather than silently using the default connection |
| No tables created | Core never reached the database | Check the connection name and credentials |
| A self-check threw at load | A build or configuration fault the plugin refuses to run with | The message names the check and the cause |
| Config edits ignored | Edited the wrong copy | Config lives in `addons/swiftlys2/plugins/Ranks/` |

---

## Points

| Problem | Cause | Solution |
|---------|-------|----------|
| Nobody earns anything | `Rank.UseCoreRankingLogic` is `false` | Set it back to `true` unless an absolute module is running |
| Nothing awarded on a quiet server | Fewer humans than `Rank.MinPlayers` (default `4`) | Lower it |
| Nothing awarded during warmup | `Rank.WarmupPoints` is `false` | Set it `true` |
| Bot kills pay nothing and record no stats | `Rank.BotsEnabled` is `false` | Set it `true`. The gate drops the whole death event |
| One event pays nothing | Its value is `0` in `points.jsonc` | `0` disables the award, not the counter |
| Points look doubled | Two scoring modules, or a module hooking `player_death` itself | Only one absolute module may run |
| Points higher than configured | Attribute awards stack on the base kill | See [Points and Events](Points-And-Events) |
| Values differ from the config | Dynamic scaling and the VIP multiplier | Both apply before rounding |
| Changing a value did not re-score history | Working as designed | Totals are the sum of what was awarded at the time |

---

## Ranks

| Problem | Cause | Solution |
|---------|-------|----------|
| Everyone is in the bottom tier | Thresholds far above your scoring pace, or a rank ladder for another scoring model | Re-tune, or use the matching example rank ladder |
| A player has no rank at all | The first tier does not start at `0` | Make the lowest `Points` zero |
| Everyone is in the top tier | The rank ladder has saturated | Re-tune, add tiers, or add [Ranks_Prestige](Module-Prestige) |
| A threshold change demoted people | Tiers are derived from points, never stored | Expected |
| Tiers look too coarse | Seven bands with an icon mode | Icon modes need one tier per icon |

---

## Scoreboard

| Problem | Cause | Solution |
|---------|-------|----------|
| No icon, but clan tags work | `FollowCS2ServerGuidelines` is `true` | Set it `false` in SwiftlyS2's core config. Leaving it on also floods the console, since core re-asserts the icon every tick |
| No icon at all | `Scoreboard.RankMode` is `Off` | Pick a mode |
| Icons are all the same | Every tier shares a `SkillGroup` | Spread them across the range |
| Icons wrong in Competitive/Wingman | `SkillGroup` out of range, or an offset | Competitive and Wingman clamp to 18 |
| Custom mode shows nothing | The addon is not downloaded by clients, or the base number is wrong | See [Custom mode](Scoreboard-And-Rank-Icons#custom-mode) |
| Custom mode: top tiers share one icon | `CustomRankMax` is below your tier count | It is a rank ladder position; raise it |
| Only your own icon is visible | Every `Scoreboard.Reveal` trigger is off | Turn at least `OnRoundStart` back on |
| Icons blank for a joining player | `Scoreboard.Reveal.JoinDelaySeconds` is too low for their connection | Raise it to `3`–`5` |
| No clan tag | `Scoreboard.Clantags` is `false` | Enable it |
| The tag flickers | Another plugin is writing `Clan` | That plugin must use the display overlay |
| Scoreboard differs from `!rank` | A display module such as prestige is active | Working as designed |

---

## Database

| Problem | Cause | Solution |
|---------|-------|----------|
| Progress lost after a crash | Unclean shutdown between saves | Lower `Database.SaveIntervalSeconds` |
| Each server has its own rank ladder | Different `TablePrefix` / `TableSuffix` | Make them identical |
| All servers share one rank ladder | Same prefix and suffix | Give each server its own |
| Players disappeared | `Database.PurgeDays` is set | Purging is permanent |
| A module wrote an unprefixed table | It built the name itself | It must use `Table(...)` |
| Players whose names hold emoji or letters like 𝓩 lose their progress on every restart or reload, and the log shows `skipped <SteamID> in this save pass` for them (MySQL/MariaDB) | Ranks before 1.2.0 created the `name` columns as `utf8mb3` | Update; the first boot converts them. On a host without schema-change rights, run the `ALTER` under [Without schema-change rights](Database#without-schema-change-rights) |
| Log: migration ledgers `awp_awp_ranks_migrations` and `awp_ranks_migrations` both exist | A release before 1.2.0 ran against the database after 1.2.0 renamed its ledger | Ranks uses the second; drop the double-prefixed one |
| PostgreSQL: `relation "PK_ranks_players" already exists` when another server starts | Ranks before 1.2.0 named primary keys without the prefix | Update. Tables an older release created keep their names, so a server **without** a prefix still collides with them — give it one too |
| A season runs longer than a month after switching `VirtualPurgeMode` to `1` | The running season lasts until the first 1st on or after its scheduled end | Expected — see [Seasons](Database#seasons) |

---

## Commands

| Problem | Cause | Solution |
|---------|-------|----------|
| A command does nothing | Another plugin registered the same name | Rename it in `commands.jsonc` |
| An admin command is refused | Missing `ranks.admin` | Grant the permission, or change it |
| A removed alias still works | Ranks before 1.0.5, or a module before its fix (WeaponStats 1.0.2, CustomCombos 1.0.2, Prestige 1.0.1) | Update it, then restart |
| A renamed command did not take effect | Command names are restart-only | Restart |
| A module's command is missing | The module is idle | Check the startup log |

---

## Menus

| Problem | Cause | Solution |
|---------|-------|----------|
| Menu keys ignore my config | The binds live in SwiftlyS2's `configs/menus/menus.jsonc` — **not** `core.jsonc`, and not in any Ranks config | Put them there. `"core.menu"` applies to every menu; a block named after the menu id (`"ranks.root"`) applies to one. See [Menus](Menus) |
| Binds still ignored after editing the right file | That menu uses the `Chat` input method, where keys do not apply | Players pick entries with `!1`, `!2`, … instead |
| Another plugin's binds apply to a Ranks menu | Two menus share an id | Ids must be plugin-namespaced; Ranks uses `ranks.*`, `weaponstats.*`, `customcombos.*`, `prestige.*` |
| A row is cut off at both ends | Menu rows are one centred line, clipped near 42 characters | Shorten the translation; long text belongs in chat |

---

## Modules

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" | Ranks core is not installed or failed to load | Fix core's own startup error first |
| "Hosting failed to start" for every plugin | A module names a contract type outside its bridge file | See [API Integration](API-Integration#2-isolate-the-contract-types) |
| A module's API binds to nothing | Its contract DLL was copied next to the consumer | Reference it with `Private="false"` |
| Duplicate awards after a reload | Unguarded `+=` in the module | `Register()` must be idempotent |
| `MissingMethodException` at call time | Contract versions differ | Rebuild both against the same contract |
