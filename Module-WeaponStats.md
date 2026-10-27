# Ranks_WeaponStats

Per-weapon and per-hitbox statistics. **Kind: data** — awards no points and does not affect ranks.

Tables: `ranks_weapon_stats`, `ranks_hit_stats`, on core's connection.

| Per weapon | Per hitgroup |
|------------|--------------|
| shots, hits, misses, damage, kills, deaths, headshots | hits, damage |

`misses` counts trigger pulls that damaged nobody. It is not `shots - hits`: one shotgun blast is a single shot that can land nine hits, so that subtraction goes negative. Weapons that deal no damage — smokes, flashes, decoys — report every shot as a miss.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!weaponstats` | `!ws` | None | Your per-weapon table, best weapon first |

Hitgroup totals have no command. They are stored and reachable through the API only.

---

## Configuration

`addons/swiftlys2/plugins/Ranks_WeaponStats/config.jsonc`

```jsonc
{
  "WeaponStats": {
    "Tracking": {
      "CountFriendlyFire": false,
      "CountAgainstBots": false,
      "CountFromBots": false
    },
    "Database": {
      "FlushIntervalSeconds": 120
    },
    "Display": {
      "TopWeapons": 10,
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
| `Tracking.CountAgainstBots` | bool | `false` | Count interactions where the victim is a bot |
| `Tracking.CountFromBots` | bool | `false` | Count deaths where the killer is a bot |
| `Database.FlushIntervalSeconds` | int | `120` | Write interval. `0` flushes only on disconnect, map change and unload |
| `Display.TopWeapons` | int | `10` | Rows in `!weaponstats` |
| `Display.MinShotsToList` | int | `10` | Hides barely-used weapons |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

---

## Tracking switches

On FFA or deathmatch set `CountFriendlyFire` to `true` — everyone is typically on one team there, so with it `false` almost nothing is recorded. Match it to core's `Rank.FfaMode`; the module warns once at startup if core reports FFA mode while it is still `false`.

Self damage is never counted. Deaths are never filtered by this switch.

The two bot switches are independent. `CountAgainstBots = false` makes accuracy read low: shots come from the weapon-fire event, which has no victim and cannot be filtered, so shots at bots count while the resulting hits do not. `misses` is unaffected — a shot that hit a bot is not counted as a miss either way. Turn both on alongside core's `PointsForBots` if you run bots and care about accuracy.

Counters are additive, so two servers sharing one database accumulate rather than overwrite. Reads merge stored rows with the caller's unflushed session delta.

---

## Reconciling with core

At the defaults, on a server without warmup, `SUM(ranks_weapon_stats.kills)` per player equals `ranks_players.kills`. Three things break that:

| Cause | Effect |
|-------|--------|
| `CountFriendlyFire: true` | Module counts team kills, core never does |
| Bot switches disagreeing with core's `PointsForBots` | The two count different populations |
| Warmup enabled | Core discards warmup deaths; this module has no warmup switch and records them |

---

## API

Publishes `Ranks.WeaponStats.Api.v1`. `Ranks_WeaponStats.Contract.dll` ships in this module's release zip under `resources/exports/`; reference it with `Private="false"`.

```csharp
public interface IWeaponStatsApi
{
    const string InterfaceKey = "Ranks.WeaponStats.Api.v1";

    Task<IReadOnlyList<WeaponStatRow>> GetWeaponsAsync(ulong steamId);
    Task<IReadOnlyList<HitGroupStatRow>> GetHitGroupsAsync(ulong steamId);
    Task<WeaponStatRow?> GetWeaponAsync(ulong steamId, string weapon);
}
```

`Weapon` is the entity designer name (`weapon_ak47`); `GetWeaponAsync` normalises either spelling. `Misses` counts trigger pulls that damaged nobody, not `Shots - Hits`. `HitGroup` is the raw engine value — `0` through `11` with a hole at `9`. Both async methods include the unflushed session delta.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Almost nothing is recorded | FFA server with `CountFriendlyFire` off | Set it `true`, and core's `Rank.FfaMode` to match |
| Accuracy looks far too low | Bots present with `CountAgainstBots` off | Turn both bot switches on |
| `!weaponstats` disagrees with `!stats` | Bot switches differ from core's, or warmup is enabled | Match the bot switches; warmup cannot be reconciled |
| Stats lost after a crash | Flush interval too long | Lower `Database.FlushIntervalSeconds` |
| No tables created | Core could not reach the database | Check core's connection name |
