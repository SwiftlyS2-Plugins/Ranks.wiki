# Ranks_WeaponStats

Per-weapon and per-hitbox statistics. **Kind: data** — awards no points, doesn't affect ranks. Seasons and resets need Ranks 1.1.0+.

| Per weapon | Per hitgroup |
|------------|--------------|
| Shots, hits, misses, damage, kills, deaths, headshots | Hits, damage |

A miss is a shot that damaged nobody.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!weaponstats` | `!ws` | None | Your per-weapon stats, best weapon first |

Also under `!rank` → Statistics, next to **Overall Hit Stats** (hitbox breakdown across all weapons). Select a weapon for its own hitbox breakdown. With seasons on, both offer This season, All time and Previous seasons. See [Menus](Menus).

---

## Configuration

`addons/swiftlys2/configs/plugins/Ranks_WeaponStats/config.jsonc`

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

| Setting | Default | Description |
|---------|---------|-------------|
| `Tracking.CountFriendlyFire` | `false` | Count hits, damage and kills on teammates. Turn on for FFA |
| `Database.FlushIntervalSeconds` | `120` | Save interval. `0` = only on disconnect, map change and unload. Restart to apply |
| `Display.MinShotsToList` | `10` | Hide weapons with fewer shots |
| `General.DetailedLogging` | `false` | Extra console logging |

Bots, `MinPlayers`, warmup and seasons follow core's settings.

---

## Resets and purges

| Action | Clears |
|--------|--------|
| `!resetrank`, `!resetmyrank`, Settings → Reset my rank | The player's weapon stats — with seasons on, this season's only |
| Purge (`Database.PurgeDays`) | Everything the player has |

A reset or purge that fails is retried with the next save. One the database refuses three times is dropped, with an error in the log. Connection failures, deadlocks, lock waits and timeouts the database driver reports as transient never count toward the three.

Tables: `ranks_weapon_stats`, `ranks_hit_stats`, `ranks_weapon_hit_stats` (all time), each with a `_period` twin (per season).

---

## API

Publishes `Ranks.WeaponStats.Api.v1`. Reference `resources/exports/Ranks_WeaponStats.Contract.dll` from the release zip with `Private="false"`.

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

- Without `period`: all-time totals. With one: a period id from core (`IRanksApi.CurrentPeriod`, `GetPeriodsAsync()`) or `AllTime`.
- Unsaved stats are included in all-time and current-season results.
- `Weapon` is the designer name, such as `weapon_ak47`; `GetWeaponAsync` accepts it with or without the prefix.
- `HitGroup` is the engine value, `0`–`11` (no `9`). Only hits have one.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Almost nothing is recorded | FFA server with `CountFriendlyFire` off | Set it `true`, and core's `Rank.FfaMode` to match |
| Accuracy looks far too low | Bots on the server with core's `Rank.BotsEnabled` off | Turn `Rank.BotsEnabled` on |
| `!weaponstats` kills differ from `!stats` | `CountFriendlyFire` is on: team kills count here, never in core | Expected |
| Stats lost after a crash | Long flush interval | Lower `Database.FlushIntervalSeconds` |
| No tables created | Core could not reach the database | Check core's `Database.Connection` |
| A past season shows no weapon stats | It ended before 1.1.0, or it is **Before seasons** | Expected; see **All time** |
| Log: "this Ranks version has no seasons" | Ranks older than 1.1.0 | Update Ranks; until then stats are all-time only |
| Rows with `steam_id` `0` in the weapon tables | Ranks_WeaponStats before 1.1.4, with SwiftlyS2's strict Steam authorization, saved players Steam confirmed late there | Update; the next server start removes them |
| Error "gave up resetting" or "gave up deleting" | The database refused the delete three times: no `DELETE` permission, or a `_period` table is missing, which a purge needs even with seasons off | Fix what the error names, then reset the player again; purged players' rows go at the next server start |
