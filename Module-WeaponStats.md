# Ranks_WeaponStats

Per-weapon and per-hitbox statistics. **Kind: data** — awards no points and does not affect ranks.

Requires Ranks 1.1.0 for seasons and resets. With an older Ranks it works as 1.0.2 did — all time only — and says so once in the log.

Tables: `ranks_weapon_stats`, `ranks_hit_stats`, `ranks_weapon_hit_stats` (all time), plus `ranks_weapon_stats_period`, `ranks_hit_stats_period`, `ranks_weapon_hit_stats_period` (per season), on core's connection. Version 1.1.0 creates the three per-season tables on its first start.

| Per weapon | Per hitgroup |
|------------|--------------|
| shots, hits, misses, damage, kills, deaths, headshots | hits, damage |

`misses` counts trigger pulls that damaged nobody. It is not `shots - hits`: one shotgun blast is a single shot that can land nine hits, so that subtraction goes negative. Weapons that deal no damage — smokes, flashes, decoys — report every shot as a miss.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!weaponstats` | `!ws` | None | Your per-weapon table, best weapon first |

This module adds **two** rows under `!rank` → Statistics: **Weapon stats** (what
`!weaponstats` opens) and **Overall Hit Stats**, the per-hitbox breakdown across
every gun. Selecting a weapon in the first opens that gun's own hitbox breakdown.
Hitgroup totals have no command of their own — the menu rows are the only way to
see them in game, alongside the API. See [Menus](Menus).

With core's seasons on (`Database.VirtualPurgeMode` `1`, or `VirtualPurgeDays` above zero), both rows — and
`!weaponstats` — open on **This season**, **All time** and **Previous seasons**
first. With seasons off they open their lists directly, as they always did.

---

## Seasons

The module has no season setting of its own; it follows core's `Database.VirtualPurgeMode` and `VirtualPurgeDays`. While seasons are on, every write lands twice in one transaction: in the all-time tables exactly as before, and in the per-season tables under the season it was earned in. When a season ends, everything not yet written is flushed into the season that ended. While seasons are off nothing is written per season.

The all-time tables keep their meaning — lifetime totals — whether or not seasons are on.

Per-season figures start once 1.1.0 is installed with seasons on. Seasons that closed before that, and **Before seasons**, open empty in these menus; those figures are under **All time**.

## Resets and purges

`!resetrank`, `!resetmyrank` and the reset in core's Settings menu clear weapon statistics too:

| Seasons | What a reset clears |
|---------|---------------------|
| Off | Every all-time row the player has |
| On | This season's rows, after taking them off the all-time totals. Past seasons stay, as they do in core |

A purge removes everything the player has — all time and every season. A purge that happened while the module was not loaded is caught up on the next server start, in all six tables.

---

## Configuration

`addons/swiftlys2/plugins/Ranks_WeaponStats/config.jsonc`

```jsonc
{
  "WeaponStats": {
    "Tracking": {
      "CountFriendlyFire": false
    },
    "Database": {
      "FlushIntervalSeconds": 120
    },
    "Display": {
      "MinShotsToList": 10
    },
    "General": {
      "DetailedLogging": false
    }
  }
}
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Tracking.CountFriendlyFire` | bool | `false` | Count hits, damage, hitgroups and kills against your own team |
| `Database.FlushIntervalSeconds` | int | `120` | Write interval. `0` flushes only on disconnect, map change and unload |
| `Display.MinShotsToList` | int | `10` | Hide weapons fired fewer times than this |
| `Display.MinShotsToList` | int | `10` | Hides barely-used weapons |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

---

## Tracking switches

On FFA or deathmatch set `CountFriendlyFire` to `true` — everyone is typically on one team there, so with it `false` almost nothing is recorded. Match it to core's `Rank.FfaMode`; the module warns once at startup if core reports FFA mode while it is still `false`.

Self damage is never counted. Deaths are never filtered by this switch.

The module has no bot switch — it reads core's `Rank.BotsEnabled`, so one flip covers core and every module. With it off, accuracy reads low: shots come from the weapon-fire event, which has no victim and cannot be filtered, so shots at bots count while the resulting hits do not. `misses` is unaffected — a shot that hit a bot is not counted as a miss either way. Turn `Rank.BotsEnabled` on if you run bots and care about accuracy.

Counters are additive, so two servers sharing one database accumulate rather than overwrite. Reads merge stored rows with the caller's unflushed session delta.

---

## Reconciling with core

At the defaults, on a server without warmup, `SUM(ranks_weapon_stats.kills)` per player equals `ranks_players.kills`. Three things break that:

| Cause | Effect |
|-------|--------|
| `CountFriendlyFire: true` | Module counts team kills, core never does |
| Bot switches disagreeing with core's `BotsEnabled` | The two count different populations |
| Warmup enabled | Core discards warmup deaths; this module has no warmup switch and records them |

---

## API

Publishes `Ranks.WeaponStats.Api.v1`. `Ranks_WeaponStats.Contract.dll` ships in this module's release zip twice — under `resources/exports/`, the copy every other plugin binds to, and beside `Ranks_WeaponStats.dll`, so the module still loads when it is installed on an already-running server. Reference it with `Private="false"`.

```csharp
public interface IWeaponStatsApi
{
    const string InterfaceKey = "Ranks.WeaponStats.Api.v1";
    const long AllTime = -1;

    Task<IReadOnlyList<WeaponStatRow>> GetWeaponsAsync(ulong steamId);
    Task<IReadOnlyList<HitGroupStatRow>> GetHitGroupsAsync(ulong steamId);
    Task<IReadOnlyList<WeaponHitGroupStatRow>> GetWeaponHitGroupsAsync(ulong steamId);
    Task<WeaponStatRow?> GetWeaponAsync(ulong steamId, string weapon);

    Task<IReadOnlyList<WeaponStatRow>> GetWeaponsAsync(ulong steamId, long period);
    Task<IReadOnlyList<HitGroupStatRow>> GetHitGroupsAsync(ulong steamId, long period);
    Task<IReadOnlyList<WeaponHitGroupStatRow>> GetWeaponHitGroupsAsync(ulong steamId, long period);
    Task<WeaponStatRow?> GetWeaponAsync(ulong steamId, string weapon, long period);
}
```

`Weapon` is the entity designer name (`weapon_ak47`); `GetWeaponAsync` normalises either spelling. `Misses` counts trigger pulls that damaged nobody, not `Shots - Hits`. `HitGroup` is the raw engine value — `0` through `11` with a hole at `9`; only landed hits appear, since a miss has no hitgroup. `GetWeaponHitGroupsAsync` is the same distribution split by weapon; summed over weapons it reproduces `GetHitGroupsAsync` exactly.

The overloads without `period` return all-time totals, as they always did, including the unflushed session delta. A `period` is one of core's period ids (`IRanksApi.CurrentPeriod`, `GetPeriodsAsync()`), or `IWeaponStatsApi.AllTime`. A season includes the unflushed session delta only while it is core's current season.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Almost nothing is recorded | FFA server with `CountFriendlyFire` off | Set it `true`, and core's `Rank.FfaMode` to match |
| Accuracy looks far too low | Bots present with core's `Rank.BotsEnabled` off | Turn `Rank.BotsEnabled` on |
| `!weaponstats` disagrees with `!stats` | Bot switches differ from core's, or warmup is enabled | Match the bot switches; warmup cannot be reconciled |
| Stats lost after a crash | Flush interval too long | Lower `Database.FlushIntervalSeconds` |
| No tables created | Core could not reach the database | Check core's connection name |
| A past season shows no weapon stats | It closed before 1.1.0 was installed, or it is **Before seasons** | Expected; those figures are under **All time** |
| Log: "this Ranks version has no seasons" | Ranks is older than 1.1.0 | Update Ranks; until then stats are all time only and resets do not clear them |
