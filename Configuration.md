If you need a clean copy of the config, get it [here](https://github.com/Soapiee/TFQuiz/blob/main/core/src/main/resources/config.yml)  

    update_notification: true
    language: lang_en
    save_player_inventories: false
    empty_inv_on_arena_join: true
    enforce_survival_mode: true
    enforce_lobby_spawn: false
    lobby_spawn:
      world: world
      x: 0
      y: 64
      z: 0
      yaw: -180
      pitch: 0
    disallowed_commands:
      - '/example1'

___
### Update Notification
    plugin_update_notification: false  
Default: true  
Do you want there to be notifications when there is an update available?  
This includes one sent in console on server startup, and one sent to admins when they log in.

___
### Language
    language: lang_nl
Default: `lang_en`  
Valid languages: `lang_en`, `lang_es`, `lang_de`, `lang_fr`, `lang_nl`  
[Added in version 1.5.1]

___
### Player Inventory Backups
    save_player_inventories: true
Default: false  
Whether to save a backup of player inventories to a file when they are in an arena or not.

___
### Empty Player Inventories
    empty_inv_on_arena_join: true
Default: true  
Whether to clear players inventories when they join an arena (it will be restored when they leave the arena)

___
### Enforce Survival
    enforce_survival_mode: true
Default: false  
Prevent players who are not in Survival mode to join games

___
### Force a Lobby Spawn Point
    enforce_lobby_spawn: true
Default: false  
When a player joins the server, they are teleported here.  
NOTE: If false and your server crashes, players who were in arenas, will physically re-join inside the arena map/location

___
### Set a Lobby Spawn Point
    lobby_spawn:
      world: world
      x: 0
      y: 64
      z: 0
      yaw: -180
      pitch: 0
Where you want players to be teleported to after they leave an arena, or where they spawn on server join (if the above setting is true)

___
### Disallowed Commands
    disallowed_commands:
      - '/spawn'
      - '/tpaccept'
      - '/home'
      - '/afk'
Default: disallowed_commands: []  
List commands that you want to be disallowed whilst the player is in an arena.

___
### Arena Flags
    arena_flags:
      allow_fall_damage: false
      allow_pvp_damage: false
      allow_hunger: false
      allow_block_break: false
      allow_block_place: false
      allow_teleport: false

| Flag | Description |
| ------------- | ------------- |
| `allow_fall_damage:` | Should players take fall damage |
| `allow_pvp_damage:` | Can players deal damage to other players |
| `allow_hunger:` | Will a player lose hunger (they also cannot be satiated) |
| `allow_block_break:` | Can players break blocks |
| `allow_block_place:` | Can players place blocks |
| `allow_teleport:` | Should players be able to teleport |