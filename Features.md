# Features

| Feature | What you get |
|---------|--------------|
| Points and ranks | Points per event, a named rank ladder, killstreaks, VIP and dynamic multipliers — [Points and Events](Points-And-Events), [Rank Ladder](Rank-Ladder) |
| Gameplay stats | Kills, deaths, assists, headshots, accuracy, rounds, matches, bomb plants and defuses — [Menus](Menus#main-statistics) |
| Playtime | Time on the server per player — `!mytime`, `!ttop` |
| Leaderboards | By points and by playtime; select a player to see their stats — [Menus](Menus) |
| Seasons | Optional monthly or every-N-days rank reset; past seasons and all time stay browsable — [Database](Database#seasons) |
| In-game menu | Rank, stats, leaderboards, settings and help in one menu, `!rank` — [Menus](Menus) |
| Chat messages | Points gained and lost, rank ups and downs, optional per-round summary — [Configuration](Configuration#points) |
| Scoreboard ranks | Premier, Competitive, Wingman or a custom icon set, rank clan tags, points in the score column — [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons) |
| Everyone's rank visible | All players see each other's rank icons — [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons#revealing-everyones-rank) |
| Player settings | Point messages on or off, reset own rank — `!rank` → Settings |
| Admin commands | Set, give, remove or reset points, by name, SteamID or group — [Commands](Commands#admin-commands) |
| Databases | MySQL, MariaDB, PostgreSQL or SQLite; one connection shared with every module — [Database](Database) |
| Multi-server | One shared database, or a ladder per server — [Database](Database#prefixes-and-suffixes) |
| Purging | Optional deletion of inactive players — [Database](Database#purging) |
| Live config reload | Most settings apply on save — [Configuration](Configuration) |
| Translations | English and Finnish |
| Module API | Other plugins read ranks, award points and add menu rows — [API Reference](API-Reference) |

---

## Modules

| Module | Adds |
|--------|------|
| [Ranks_WeaponStats](Module-WeaponStats) | Per-weapon and per-hitbox stats, `!weaponstats` |
| [Ranks_EloPoints](Module-EloPoints) | Elo rating instead of per-kill points |
| [Ranks_CustomCombos](Module-CustomCombos) | Your own kill combos, `!combos` |
| [Ranks_Prestige](Module-Prestige) | Prestige levels, `!prestige` |

---

## Not included

| | Instead |
|---|---|
| A HUD | CS2's own scoreboard |
| Weapon, combo or rating tracking | [Modules](Modules) |
| A web panel | Read the database tables, or use the [API](API-Reference) |
