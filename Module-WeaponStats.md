# Ranks_WeaponStats

Per-weapon and per-hitbox statistics. **Kind: data** — awards no points and does not affect ranks.

Tables: `ranks_weapon_stats`, `ranks_hit_stats`, `ranks_weapon_hit_stats`, on core's connection.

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

    Task<IReadOnlyList<WeaponStatRow>> GetWeaponsAsync(ulong steamId);
    Task<IReadOnlyList<HitGroupStatRow>> GetHitGroupsAsync(ulong steamId);
    Task<IReadOnlyList<WeaponHitGroupStatRow>> GetWeaponHitGroupsAsync(ulong steamId);
    Task<WeaponStatRow?> GetWeaponAsync(ulong steamId, string weapon);
}
```

`Weapon` is the entity designer name (`weapon_ak47`); `GetWeaponAsync` normalises either spelling. `Misses` counts trigger pulls that damaged nobody, not `Shots - Hits`. `HitGroup` is the raw engine value — `0` through `11` with a hole at `9`; only landed hits appear, since a miss has no hitgroup. `GetWeaponHitGroupsAsync` is the same distribution split by weapon; summed over weapons it reproduces `GetHitGroupsAsync` exactly. All three async methods include the unflushed session delta.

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
