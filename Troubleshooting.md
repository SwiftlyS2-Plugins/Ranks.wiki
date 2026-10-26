# Troubleshooting

Symptoms, causes and fixes. Module-specific problems are on each module's own page.

---

## Installation and startup

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Plugin does not load | Wrong SwiftlyS2 version | Ranks targets .NET 10 and the current SwiftlyS2; check the server log for a load error |
| Startup aborts on the connection | `Database.Connection` names an entry that does not exist in `configs/database.jsonc` | Fix the name. **Core refuses to start on purpose** — SwiftlyS2 would silently fall back to the default connection, writing every rank to the wrong database |
| No tables created | Core never reached the database | Check the connection name and credentials; core creates its tables on first load |
| A self-check threw at load | A build or configuration fault the plugin will not run with | The message names the check; this is intentional — see [Building](Building#self-checks) |
| Config file not picked up | Edited the wrong copy | Config lives in `addons/swiftlys2/plugins/Ranks/`, not next to the DLL |

---

## Points and scoring

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Nobody earns anything | `Rank.UseCoreRankingLogic` is `false` | That is the switch for an absolute module. Set it back to `true` if you are not running one |
| Nothing awarded on a quiet server | Fewer humans than `Rank.MinPlayers` (default `4`) | Lower it, or accept it |
| Nothing awarded during warmup | `Rank.WarmupPoints` is `false` (default) | Set it `true` if warmup should count |
| Bot kills pay nothing | `Rank.PointsForBots` is `false` (default) | Set it `true` |
| Bot kills also record **no stats** | Same switch — the death event is dropped entirely | Working as designed. See [Points and Events](Points-And-Events#gates) |
| One event pays nothing | Its value is `0` in `points.jsonc` | `0` disables the award and the chat line, but **not** the counter |
| Points look doubled | Two scoring modules, or a module hooking `player_death` itself | Only one absolute module may run; a module must score through `AddPoints` |
| Points look too high generally | Attribute awards stack on the base kill | A knife headshot is `kill` + `headshot` + `knife_kill`. See [the catalogue](Points-And-Events#the-catalogue-stacks) |
| Values differ from what is configured | Dynamic scaling and the VIP multiplier | Both apply before rounding. See [Scaling](Points-And-Events#scaling) |
| Changing a value did not re-score history | Working as designed | Totals are the sum of what was awarded at the time; nothing recalculates |

---

## Ranks and the ladder

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Everyone is in the bottom tier | Thresholds far above your scoring pace, or a ladder meant for another scoring model | Re-tune, or use the matching example ladder |
| A player has no rank at all | The first tier does not start at `0` | Make the lowest `Points` zero |
| Everyone is in the top tier | The ladder has saturated | Re-tune, add tiers, or add [Ranks_Prestige](Module-Prestige). See [Ladders saturate](Rank-Ladder#ladders-saturate) |
| A threshold change demoted people instantly | Tiers are derived from points, never stored | Expected. Announce changes first |
| Tiers look too coarse | Seven bands with an icon mode | Icon modes need a finer ladder — 18 for Competitive. See [How many tiers](Rank-Ladder#how-many-tiers) |

---

## Scoreboard and icons

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| **No icon at all, but clan tags work** | `FollowCS2ServerGuidelines` is `true` in SwiftlyS2's core config | Set it to `false`. The rank fields are protected schema fields, so the write throws and is caught — look for one warning per scoreboard update |
| No icon at all | `Scoreboard.RankMode` is `Off` | Pick a mode |
| Icons are all the same | Every tier shares a `SkillGroup` | Spread them across the range |
| Icons look wrong in Competitive/Wingman/DangerZone | `SkillGroup` values out of range, or an offset | Competitive and Wingman clamp to 18, Danger Zone to 15; check `SkillGroupOffset` |
| Custom mode shows nothing | The Workshop addon is not mounted on the client, or the base number is wrong | Clients need the addon downloaded. See [Custom mode](Scoreboard-And-Rank-Icons#custom-mode-shipping-your-own-icon-set) |
| Custom mode: top tiers share one icon | `CustomRankMax` is below your tier count | It is a **ladder position**, not an icon number — raise it to at least the number of tiers |
| No clan tag | `Scoreboard.Clantags` is `false` | Enable it |
| The tag flickers | Another plugin is writing `Clan` | Core rewrites it on every apply; the other plugin must use the display overlay |
| Scoreboard number differs from `!rank` | A display module such as prestige is active | Working as designed — `!rank` is the real total |

---

## Database

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| Progress lost after a crash | Unclean shutdown between saves | Lower `Database.SaveIntervalSeconds`; a clean disconnect always flushes |
| Each server has its own ladder unintentionally | Different `TablePrefix` / `TableSuffix` | Make them identical across servers |
| All servers share one ladder unintentionally | Same prefix and suffix | Give each server its own |
| Players disappeared | `Database.PurgeDays` is set | Purging is permanent; a purged player returns new at `StartPoints` |
| A module wrote an unprefixed table | It built the name itself | It must use `Table(...)`. See [API Integration](API-Integration#5-migrations) |

---

## Commands

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| A command does nothing | Another plugin registered the same name | Rename it in `commands.jsonc` |
| An admin command is refused | Missing `ranks.admin` | Grant the permission, or change it in `commands.jsonc` |
| A removed alias still works | **The binder appends file entries onto model defaults** | An alias cannot be removed by deleting its line — override the whole `Aliases` list |
| A renamed command did not take effect | Command names are restart-only | Restart; a reload cannot drop the old registration |
| A module's command is missing | The module is idle | Check the startup log for its "this module is idle" warning |

---

## Modules

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| "this module is idle" | Ranks core is not installed or failed to load | Install core; fix core's own startup error first |
| A module loaded before core and never attached | Should not happen | The handshake re-runs on every load and unload. If it persists, check for an acquisition exception in the log |
| **"Hosting failed to start" for every plugin** | A module names a contract type outside its bridge file | The JIT isolation rule. See [API Integration](API-Integration#2-the-jit-isolation-rule) |
| A module's API binds to nothing | Its contract DLL was copied next to the consumer | Reference it from the module's `resources/exports/` with `Private="false"` |
| Duplicate awards after a reload | Unguarded `+=` in the module | `Register()` must be idempotent; the handshake re-runs |
| `MissingMethodException` at call time | Contract versions differ between core and the module | The API is additive-only after 1.0; rebuild both against the same contract |

---

## Still stuck

Turn on `General.DetailedLogging` in core's config — and the module's, if one is involved. It
narrates the expected flow, so the point where reality diverges is usually visible in one map.

> [!NOTE]
> **Warnings and errors print regardless of that switch.** Turning it on adds narration; it does not
> reveal hidden errors.

Then open an issue with the server log, the relevant config section, and what you expected instead.

---

## Next steps

- [Configuration](Configuration) — every setting
- [Modules](Modules) — per-module troubleshooting
