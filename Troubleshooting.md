# Troubleshooting

Module problems are on each module's page. `General.DetailedLogging` adds more console output; warnings and errors always print.

---

## Startup

| Problem | Cause | Solution |
|---------|-------|----------|
| Plugin does not load | Wrong SwiftlyS2 version | Check the server log for a load error |
| Startup aborts on the connection | `Database.Connection` names no entry in `configs/database.jsonc` | Fix the name |
| No tables created | Ranks never reached the database | Check the connection name and credentials |
| Config edits ignored | Edited the wrong copy | Config lives in `addons/swiftlys2/configs/plugins/Ranks/` |
| A setting change did nothing | Some settings apply only on restart | Restart — see [Configuration](Configuration) |

---

## Points

| Problem | Cause | Solution |
|---------|-------|----------|
| Nobody earns anything | `Rank.UseCoreRankingLogic` is `false` and no absolute module is running | Set it `true` |
| Kills pay nothing, but points move at match end | An absolute module such as EloPoints owns scoring | Expected |
| Warning "Rank.UseCoreRankingLogic is false and no module has claimed scoring" | `Rank.UseCoreRankingLogic` is `false` and no absolute module is installed | Set it `true` |
| Warning "Rank.UseCoreRankingLogic is false and no module has claimed scoring" | The absolute module is too old to claim scoring, such as Ranks_EloPoints before 1.2.0 | Update the module |
| Warning "has claimed scoring, so core awards no points of its own" | An absolute module runs while `Rank.UseCoreRankingLogic` is `true` | Expected. Set it `false` to silence the warning |
| Error "tried to claim scoring, but … already holds it" | Two absolute modules are installed | Remove one |
| Nothing awarded on a quiet server | Fewer humans than `Rank.MinPlayers` (default `4`) | Lower it |
| Nothing awarded during warmup | `Rank.WarmupPoints` is `false` | Set it `true` |
| Bot kills pay nothing and record no stats | `Rank.BotsEnabled` is `false` | Set it `true` |
| Nothing recorded while bots fill a team | A team is all bots and `Rank.BotsEnabled` is `false` | Set it `true`, or add humans |
| One event pays nothing | Its value is `0` in `points.jsonc` | Give it a value |
| No point messages for anyone | `Points.ShowPointMessages` is `false` | Set it `true` |
| Points look doubled | Two scoring modules, or a module hooking `player_death` itself | Run one absolute module at most |
| Points higher than configured | Bonuses stack on the base kill | See [Points and Events](Points-And-Events) |
| Values differ from the config | Dynamic scaling and the VIP multiplier | Expected |
| Changing a value did not re-score history | Changes apply to new events only | Expected |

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
| No icon, but clan tags work | `FollowCS2ServerGuidelines` is `true` | Set it `false` in SwiftlyS2's core config |
| No icon at all | `Scoreboard.RankMode` is `0` | Pick a mode |
| Icons are all the same | Every tier shares a `SkillGroup` | Spread them across the range |
| Icons wrong in Competitive/Wingman | `SkillGroup` out of range, or an offset | Competitive and Wingman clamp to 18 |
| Custom mode shows nothing | The addon is not downloaded by clients, or the base number is wrong | See [Custom mode](Scoreboard-And-Rank-Icons#custom-mode) |
| Custom mode: top tiers share one icon | `CustomRankMax` is below your tier count | Raise it |
| Custom mode: tiers count up one icon at a time, even with `SkillGroupOffset` set | `SkillGroupOffset` does nothing in Custom mode | Set `Scoreboard.CustomRankStep` — see [Spacing tiers apart](Scoreboard-And-Rank-Icons#spacing-tiers-apart) |
| Only your own icon is visible | Every `Scoreboard.Reveal` trigger is off | Turn at least `OnRoundStart` back on |
| Icons blank for a joining player | `Scoreboard.Reveal.JoinDelaySeconds` is too low for their connection | Raise it to `3`–`5` |
| No clan tag | `Scoreboard.Clantags` is `false` | Enable it |
| The tag flickers | Another plugin is writing the clan tag | Remove it, or turn off `Scoreboard.Clantags` |
| Scoreboard differs from `!rank` | A display module such as Prestige is active | Expected |

---

## Database

| Problem | Cause | Solution |
|---------|-------|----------|
| Progress lost after a crash | Unclean shutdown between saves | Lower `Database.SaveIntervalSeconds` |
| Each server has its own rank ladder | Different `TablePrefix` / `TableSuffix` | Make them identical |
| All servers share one rank ladder | Same prefix and suffix | Give each server its own |
| Players disappeared | `Database.PurgeDays` is set | Purging is permanent |
| A module wrote an unprefixed table | It built the name itself | It must use `Table(...)` |
| Players with emoji or letters like 𝓩 in their name lose progress on every restart; the log shows `skipped <SteamID> in this save pass` (MySQL/MariaDB) | Ranks before 1.2.0 created the `name` columns as `utf8mb3` | Update; the first start converts them. Without schema-change rights, run the `ALTER` under [Without schema-change rights](Database#without-schema-change-rights) |
| Log: migration ledgers `awp_awp_ranks_migrations` and `awp_ranks_migrations` both exist | A release before 1.2.0 ran after 1.2.0 renamed its ledger | Ranks uses the second; drop the double-prefixed one |
| PostgreSQL: `relation "PK_ranks_players" already exists` when another server starts | Ranks before 1.2.0 named primary keys without the prefix | Update, and give every server sharing the database a prefix |
| A season runs longer than a month after switching `VirtualPurgeMode` to `1` | The running season ends on the first 1st after its scheduled end | Expected — see [Seasons](Database#seasons) |
| Everyone's playtime starts at 0 after updating to 1.3.0 | Time played before 1.3.0 was never measured | Bring it over from LVL Ranks, K4-LevelRanks, K4-System or K4-Zenith with [Ranks_Importer](https://github.com/SwiftlyS2-Plugins/PluginDataImporters) 1.1.0 or later |
| Nothing is recorded after updating to 1.3.0, and the log says a table is not readable | The host does not allow schema changes, so the `playtime` column was never added | Run the `ALTER`s under [Without schema-change rights](Database#without-schema-change-rights), then restart |
| Right after a module is installed or updated on a running server, its log shows a write that `failed; they are buffered for retry` | Its tables were still being created | Expected — the write is saved with the next one. See [Migrations](Database#migrations) |

---

## Commands

| Problem | Cause | Solution |
|---------|-------|----------|
| A command does nothing | Another plugin registered the same name | Rename it in `commands.jsonc` |
| An admin command is refused | Missing `ranks.admin` | Grant the permission, or change it |
| A removed alias still works | Ranks before 1.0.5, or a module before its fix (WeaponStats 1.0.2, CustomCombos 1.0.2, Prestige 1.0.1) | Update it, then restart |
| A command change did not take effect | `commands.jsonc` is read only at start | Restart |
| A module's command is missing | The module is idle | Check the startup log |

---

## Menus

| Problem | Cause | Solution |
|---------|-------|----------|
| Menu keys ignore my config | Keys live in SwiftlyS2's `configs/menus/menus.jsonc`, not `core.jsonc` or any Ranks file | Set them there — see [Menus](Menus#keys) |
| Keys still ignored after editing the right file | That menu uses the `Chat` input method | Players pick entries with `!1`, `!2`, … |
| Another plugin's keys apply to a Ranks menu | Two menus share an id | Ranks uses `ranks.*`, `weaponstats.*`, `customcombos.*`, `prestige.*`; the other plugin must not |
| A row is cut off at both ends | Menu rows are one centred line, clipped near 42 characters | Shorten the translation |
| With CustomHUD, **Main statistics** shows plain rows instead of tiles | CustomHUD draws nine tiles, and 1.3.0 added a tenth line, Playtime | Expected until CustomHUD draws a playtime tile |

---

## Modules

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" | Ranks core is not installed or failed to load | Fix core's own startup error first |
| "Hosting failed to start" for every plugin | A module names a contract type outside its bridge file | See [API Integration](API-Integration#2-isolate-the-contract-types) |
| A module's API binds to nothing | Its contract DLL was copied next to the consumer | Reference it with `Private="false"` |
| Duplicate awards after a reload | Unguarded `+=` in the module | `Register()` must be idempotent |
| `MissingMethodException` at call time | Contract versions differ | Rebuild both against the same contract |
