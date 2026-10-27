# Ranks_WeaponStats

Per-weapon and per-hitbox statistics. **Kind: data** — it awards no points and does not affect
ranks. Installing or removing it leaves core's ladder untouched.

---

## What it records

| Per weapon | Per hitgroup |
|------------|--------------|
| shots, hits, damage, kills, deaths, headshots | hits, damage |

Two tables, both on core's connection and both prefixed like everything else:
`ranks_weapon_stats` and `ranks_hit_stats`.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!weaponstats` | `!ws` | None | Your per-weapon table, best weapon first |

> [!NOTE]
> **Hitgroup totals have no command.** They are collected and stored, and reachable through the
> published API, but nothing in this module prints them in chat.

---

## Configuration

Config file: `addons/swiftlys2/plugins/Ranks_WeaponStats/config.jsonc`

<details open>
<summary>Default <code>config.jsonc</code></summary>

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

</details>

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Tracking.CountFriendlyFire` | bool | `false` | Count hits, damage, hitgroups and kills against your own team |
| `Tracking.CountAgainstBots` | bool | `false` | Count interactions where the **victim** is a bot |
| `Tracking.CountFromBots` | bool | `false` | Count deaths where the **killer** is a bot |
| `Database.FlushIntervalSeconds` | int | `120` | How often counters are written; `0` flushes only on disconnect, map change and unload |
| `Display.TopWeapons` | int | `10` | Rows in `!weaponstats` |
| `Display.MinShotsToList` | int | `10` | Hides weapons barely touched |
| `General.DetailedLogging` | bool | `false` | Narrates expected flow |

---

## Friendly fire — match this to your game mode

**On a normal team server leave it `false`.** Shooting a teammate is not combat performance, and
counting it lets someone pad damage and accuracy on their own side.

**On FFA or deathmatch set it `true`.** Everyone is typically on one team there, so with it `false`
the module sees nearly every kill as friendly fire and records **almost nothing**.

Core carries the matching switch in `Rank.FfaMode`; set both the same way.

> [!NOTE]
> The module warns once at startup if core reports FFA mode while this is still `false` — the
> symptom otherwise looks like a broken plugin rather than a setting.

**Self damage is never counted** under any mode, and **deaths are never filtered by this switch**:
being killed by a teammate is still a death.

---

## The two bot switches

Independent on purpose — set either, both or neither. The usual reason to split them is a practice
server where bot kills are padding but deaths to bots still matter.

Both default to `false`, matching core's `Rank.PointsForBots`.

> [!WARNING]
> **`CountAgainstBots = false` makes accuracy read low.** Shots come from the weapon-fire event,
> which has no victim and therefore cannot be filtered — shots at bots count while the resulting
> hits do not. Nothing can fix this; the event carries no target. Turn both switches **on**
> (alongside core's `PointsForBots`) if you run bots and care about accuracy.

Neither switch gives bots rows of their own — a bot has no SteamID64 to key them to.

---

## Reconciling with core

At the shipped defaults, on a server **without warmup**, this module's totals line up with core's:

```
SUM(ranks_weapon_stats.kills) per player  ==  ranks_players.kills
```

Three things break that, all of them deliberate choices:

| Cause | Effect |
|-------|--------|
| `CountFriendlyFire: true` | Module counts team kills, core never does — module runs **high** |
| Bot switches disagreeing with core's `PointsForBots` | The two sides count different populations |
| **Warmup** | See below |

> [!WARNING]
> **Warmup is an unavoidable divergence.** Core discards warmup deaths entirely when
> `Rank.WarmupPoints` is off; this module has no warmup switch and records them, so its totals run
> ahead on any server with warmup enabled. There is no setting that reconciles the two today.

---

## How it works

**Collection.** The weapon-fire event increments shots, the hurt event adds hits, damage and the
hitgroup, and the death event records kills, headshots and deaths. The tracking switches decide
which of those count; the shot counter is the one that cannot be filtered, since the fire event
names no victim.

**Persistence.** Counters flush on the timer, on disconnect, on map change and on unload. Writes
are **additive** rather than absolute, so two servers sharing one database accumulate instead of
overwriting each other, and nothing has to be read back when a player connects.

**Reading.** `!weaponstats` and the API both merge the stored rows with the caller's unflushed
session delta, so a figure never lags a flush interval behind what just happened.

---

## For plugin developers

Publishes `Ranks.WeaponStats.Api.v1`. `Ranks_WeaponStats.Contract.dll` ships in this module's
release zip under `resources/exports/` — reference it with `Private="false"` and **do not copy it
next to your plugin**, or the host loads a second one and binding silently stops matching.

```csharp
public interface IWeaponStatsApi
{
    const string InterfaceKey = "Ranks.WeaponStats.Api.v1";

    Task<IReadOnlyList<WeaponStatRow>> GetWeaponsAsync(ulong steamId);
    Task<IReadOnlyList<HitGroupStatRow>> GetHitGroupsAsync(ulong steamId);
    Task<WeaponStatRow?> GetWeaponAsync(ulong steamId, string weapon);
}
```

`Weapon` is the entity designer name (`weapon_ak47`, not `ak47`); `GetWeaponAsync` normalises
either spelling. `HitGroup` is the raw engine value, which is **not** a dense range — `0` through
`11` with a hole at `9`.

---

## Troubleshooting

| Problem | Possible Cause | Solution |
|---------|----------------|----------|
| "this module is idle" at startup | Ranks is not installed | Install Ranks alongside it |
| Almost nothing is recorded | FFA server with `CountFriendlyFire` off | Set it `true`, and core's `Rank.FfaMode` to match |
| Accuracy looks far too low | Bots present with `CountAgainstBots` off | Turn both bot switches on, with core's `PointsForBots` |
| `!weaponstats` disagrees with `!stats` | Bot switches differ from core's, or warmup is enabled | Match the bot switches; warmup cannot be reconciled |
| Stats lost after a crash | Flush interval too long | Lower `Database.FlushIntervalSeconds` |
| No tables created | Core could not reach the database | Check core's connection name and the startup log |

---

## Next steps

- [Modules](Modules) — how modules attach
- [Configuration](Configuration#rank) — core's matching gates
