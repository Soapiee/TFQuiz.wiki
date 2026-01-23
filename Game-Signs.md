# GameSigns

### Config setup
    signs:
      1:
        game_ID: 1
        material: OAK_WALL_SIGN
        world: world
        x: 2
        y: 65
        z: 2
        facing: south
        format:
          - '%game_ID%'
          - '%game_state%'
          - ' '
          - '%game_players%/%game_maxplayers%'

| Field | Description | Default |
| ----- | ----- | ----- |
| `1:` | The sign ID |  |
| `game_ID:` | The game ID that the sign should be linked to |  |
| `material:` | This must be a valid bukkit material and it must be a sign. If not, the default value will be used | `OAK_SIGN` |
| `world:`, `x:`, `y:`, `z:` | The location of the sign | `null` |
| `facing:` | Which direction the sign is facing | `"NORTH"` |
| `format:` | See below |  |

### Format
You can use minecraft colour codes and hex colours on the signs.  
Use the ingame command (`/tf sign edit <signID> <line> text...`), right click a game sign, or edit the format in the config to edit the text on game signs.

    signs:
      '1':
       ...
        format:
          - '%game_ID%'
          - ' '
          - 'Edit me..'

These placeholders can only be used on game signs.

| Placeholder | Description |
| ----- | ----- |
| `%game_ID%` | Returns the gameID that the sign is linked to |
| `%game_state%` | Returns the current state of the game |
| `%game_players%` | Returns a live count of players currently playing the game. This doesn't include any spectators |
| `%game_maxplayers%` | Returns the max amount of players who can join |