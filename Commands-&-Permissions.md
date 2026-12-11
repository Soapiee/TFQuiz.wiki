# Player commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /game | `tfquiz.player` | Negate this to remove access to all of the following commands | true |
|  | `tfquiz.player.*` |  | true |
| /game list | `tfquiz.player.list` | Lists all the games available, along with its status and player count | true |
| /game join | `tfquiz.player.join` | Automatically finds a game to join | true |
| /game join \<ID> | `tfquiz.player.join` | Allows player to join the game | true |
| /game leave | `tfquiz.player.join` | Allows player to leave the game | true |

# Admin commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /tf | `tfquiz.admin` | Allows access to the command | OP |
| /tf help | `tfquiz.admin` | Access to the admin help command | OP |
| /tf list | `tfquiz.admin` | Lists all the games | OP |
| /tf setspawn | `tfquiz.admin` | Set the spawn point for logging in (can be disabled in config) | OP |
| /tf game \<gameID> setspawn | `tfquiz.admin` | Sets the arena spawn point for the specified game | OP |
| /tf game \<gameID> open\|close | `tfquiz.admin` | Opens or closes the specified game. You cannot use this on games that have schedulers set up | OP |
| /tf game \<gameID> start | `tfquiz.admin` | Starts the countdown, and the game will begin once the countdown gets to 0. This bypasses the minimum required players, but there must be atleast 1 player in the game. You cannot use this on games that have schedulers set up | OP |
| /tf game \<gameID> end | `tfquiz.admin` | This ends the game at the end of that round. It will announce all those who remain in play as winners. Ending a game when its in the countdown stage, just stops the countdown, all players remain. You cannot use this on games that have schedulers set up | OP |
| /tf game \<gameID> end -without | `tfquiz.admin` | Use the flag “-without” to immediately end the game without any winners. You cannot use this on games that have schedulers set up | OP |
| /tf game \<gameID> addPlayer\|removePlayer \<player> | `tfquiz.admin` | Adds\|Removes a player from the game | OP |
| /tf game \<gameID> setHoloSpawn | `tfquiz.admin` | Sets the hologram spawn location | OP |
| /tf game \<gameID> info | `tfquiz.admin` | Displays information about that configured game | OP |
| /tf version | `tfquiz.version` | Displays the version of the plugin | OP|
| /tf reload | `tfquiz.reload` | Reloads the plugin. If you use the "confirm" flag at the end of the command, it will bypass the request to confirm a reload and do it instantly. | None |
|  | `tfquiz.admin.bypassflags` | Allows that player to bypass all arena flags | OP |

# Sign commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /tf sign list | `tfquiz.admin.sign` | Shows a list of all game signs | OP |
| /tf sign add \<gameID>| `tfquiz.admin.sign` | Adds a new game sign for the specified game | OP |
| /tf sign remove | `tfquiz.admin.sign` | Deletes an game sign that you are looking at | OP |
| /tf sign remove \<signID> | `tfquiz.admin.sign` | Deletes an game sign with that specified sign ID | OP |
| /tf sign edit \<signID> \<lineNo> "Text..." | `tfquiz.admin.sign` | Edits the text on the game sign with that specified sign ID. Alternatively you can also right click game signs to edit them | OP |
| | `tfquiz.admin.sign` | Gives the ability to right-click a sign to edit the text | OP |