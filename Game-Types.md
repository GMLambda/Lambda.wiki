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
| * `CampaignNames` | A list of campaign titles (table) |

_*Not included in gametype_base_


### Functions/Hooks
Game type provides us with some hooks to work with.

| Name          | Description   |
| ------------- |:-------------:|
| `GetPlayerRespawnTime()`          | Returns the player respawn time set by gametype setting |
| `ShouldRestartRound()`          | If the gametype should restart the round |
| `PlayerCanPickupWeapon(ply, wep)`     | [GM:PlayerCanPickupWeapon](https://wiki.facepunch.com/gmod/GM:PlayerCanPickupWeapon) |
| `PlayerCanPickupItem(ply, item)`       | [GM:PlayerCanPickupItem](https://wiki.facepunch.com/gmod/GM:PlayerCanPickupItem) |
| `GetWeaponRespawnTime()` | Returns the weapon respawn time set by gametype setting |
| `GetItemRespawnTime()` | Returns the item respawn time set by gametype setting |
| `ShouldRespawnWeapon(ent)` | Gametype will wait for all players to load (boolean) |
| `PlayerDeath(ply, inflictor, attacker)` | [GM:PlayerDeath](https://wiki.facepunch.com/gmod/GM:PlayerDeath) |
| `PlayerShouldTakeDamage(ply, attacker, inflictor)` | [GM:PlayerShouldTakeDamage](https://wiki.facepunch.com/gmod/GM:PlayerShouldTakeDamage) |
| `CanPlayerSpawn(ply, spawn)` | Return if player can spawn |
| `ShouldRespawnItem(ent)` | Returns if gametype should repawn an item |
| `GetPlayerLoadout()` | Return a table of a players loadout |
| `LoadMapScript(path, name)` | Loads the mapscript |
| `AllowPlayerTracking()` | See other players through walls |
| `IsPlayerEnemy(ply1, ply2)` | Is a player enemy to a player |
| `GetDifficultyData()` | Return difficulty metrics |
| `InitSettings()` | Initialize gametype settings |
| `GetScoreboardInfo()` | Set gametype defined information to show on scoreboard |

### Examples & Setting up
Official gametypes are located in `Lambda/gamemode/gametypes` along with it's mapscripts as can be seen [here.](https://github.com/ZehMatt/Lambda/tree/develop/gamemode/gametypes)

Custom created gametypes can be added through addons. [Here](https://github.com/ZehMatt/Lambda/files/4014160/CosmonautLambdaAddon.zip) is an example addon setup for a gametype. 
