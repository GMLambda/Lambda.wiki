Lambda comes with a few default gametypes but it also offers the ability to define a custom game type, this allows you to create your own campaign with the framework.

### Structure
A game type typically describes a list of maps in which order the maps are played. There are also a bunch of tables where you can control many aspects such as invincible NPCs per name or class, round rules, enemy classes, etc.



| Name          | Description   |
| ------------- |:-------------:|
| `Name`          | The name of the gametype (string) |
| `Base`          | The gametype that this one is based off (string) |
| `MapScript`     | Mapscript data (table) |
| `MapList`       | A table with the all map names & in order (table) |
| `PlayerSpawnClass` | What entity class is used for spawning players (string) |
| `UsingCheckpoints` | Allow use of checkpoints (boolean) |
| `WaitForPlayers` | Gametype will wait for all players to load (boolean) |
| `ClassesEnemyNPC` | A list of enemy NPCs (table) |
| `ImportantPlayerNPCNames` | A list of important NPC names (table) |
| `ImportantPlayerNPCClasses` | A list of important NPC classes (table) |
| `Settings` | A list of settings available in the gametype (table) |
| `CampaignNames` | A list of campaign titles (table) |


### Functions/Hooks
Game type provides us with some hooks to work with.



| Name          | Description   |
| ------------- |:-------------:|
| `GetPlayerRespawnTime`          | The name of the gametype (string) |
| `ShouldRestartRound`          | The gametype that this one is based off (string) |
| `PlayerCanPickupWeapon(ply, wep)`     | Mapscript data (table) |
| `PlayerCanPickupItem(ply, item)`       | A table with the all map names & in order (table) |
| `GetWeaponRespawnTime` | What entity class is used for spawning players (string) |
| `GetItemRespawnTime` | Allow use of checkpoints (boolean) |
| `ShouldRespawnWeapon(ent)` | Gametype will wait for all players to load (boolean) |
| `PlayerDeath(ply, inflictor, attacker)` | A list of enemy NPCs (table) |
| `PlayerShouldTakeDamage(ply, attacker, inflictor)` | A list of important NPC names (table) |
| `CanPlayerSpawn(ply, spawn)` | A list of important NPC classes (table) |
| `ShouldRespawnItem` | A list of settings available in the gametype (table) |
| `CampaignNames` | A list of campaign titles (table) |
| `CampaignNames` | A list of campaign titles (table) |