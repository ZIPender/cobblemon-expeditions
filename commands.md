# Commands

| Command | Who | What it does |
| --- | --- | --- |
| `/expedition check` | Everyone | Shows your running expeditions |
| `/expedition rewards` | Everyone | Shows your unclaimed rewards |
| `/expedition volume <0-100>` | Everyone | Sets the volume of this mod's sounds, saved on your client |
| `/expedition admin` | OP 2 | Opens the in-game editor |
| `/expedition reload` | OP 2 | Reloads the config |
| `/expedition finish <player>` | OP 2 | Finishes a player's expeditions now |
| `/expedition xp <player> <amount>` | OP 2 | Gives rank XP |

## Config and content

- Balance settings (power, success, loot scaling, rank, fatigue, boss cooldowns) are in
  `config/cobblemon_expeditions.json`. `/expedition reload` applies changes without a restart.
- What you change in `/expedition admin` applies at once and is saved to `config/cobblemon_expeditions/`.
- A loot entry can run a command instead of giving an item, with the placeholders `{player}`, `{uuid}` and
  `{count}`. Use it for crate keys, tokens or permissions.
