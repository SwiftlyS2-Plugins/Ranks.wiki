# Features

| Feature | Detail |
|---------|--------|
| Points and ranks | A configurable rank ladder, priced per event, with VIP and dynamic multipliers — [Points and Events](Points-And-Events), [Rank Ladder](Rank-Ladder) |
| Gameplay stats | Kills, deaths, assists, round and match results, bomb plants and defuses |
| Native scoreboard ranks | Premier, Competitive, Wingman, or a Custom icon set, plus rank clan tags — [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons) |
| Everyone's rank visible | The reveal CS2 sends once per map, re-sent on round start, on join and on rank change — [Scoreboard and Rank Icons](Scoreboard-And-Rank-Icons#revealing-everyones-rank) |
| Databases | MySQL, MariaDB, PostgreSQL or SQLite. One connection, shared with every module — [Database](Database) |
| Module API | Other plugins read ranks, react to changes, and own tables core migrates for them — [API Reference](API-Reference) |
| Live config reload | Changes apply on save. Table affixes and command names are restart-only |
| Multi-server | Table prefixes and suffixes let several servers share one database, or keep separate rank ladders |
| Player preferences | Per-player point-message toggle, persisted in `ranks_settings` |
| Seasons | Optional: every calendar month or every N days everyone's rank starts over, while every past season and an all-time board stay browsable in game — [Database](Database#seasons) |
| Maintenance | Optional inactive-player purge and a scheduled maintenance pass modules can hook |

---

## Not included

| | Instead |
|---|---|
| A HUD | Core writes CS2's own scoreboard fields |
| Per-player menus for modules | Core's menu is closed to modules |
| Weapon, combo or rating tracking | [Modules](Modules) |
| An external web panel | Read the tables directly, or consume the API |
