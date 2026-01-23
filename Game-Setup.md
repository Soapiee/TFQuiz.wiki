# Game setup
### Basic setup
      1:
        state_on_startup: RECRUITING
        minimum_players: 5
        maximum_players: 20
        countdown_seconds: 10
        maximum_rounds: 10
        broadcast_winners: true
        reward:
          type: none
        arena: false
        schedule_delay: 300
        schedule_resets: 120

| Field | Limitations | Description | Default |
| ----- | ----- | ----- | ----- |
| `1:` | Must be a number | The game ID |  |
| `state_on_startup:` | `RECRUITING` or `CLOSED` | The state of the game when the server first starts. Basically if you want players to be able to join straight away or not. | `CLOSED` |
| `minimum_players:` | number above 0 | The minimum amount of players to be in a game, before the countdown will begin | 1 |
| `maximum_players:` |  | The maximum amount of players who can join a game, before it stops accepting new players | 5 |
| `countdown_seconds:` |  | The length of the countdown (in seconds) once the minimum amount of players is reached | 10 |
| `maximum_rounds:` |  | Maximum amount of rounds to reach before ending the game. It will end earlier if there is 1 player remaining | 10 |
| `broadcast_winners:` | boolean | Whether to announce the winner of a game to the whole server | true |
| `reward:` |  | Scroll down for the correct reward format + examples |  |
| `arena:` | boolean |  | false |
| `schedule_delay:` |  | How long to wait before the game is opened (in seconds). This only works when the arena option is false | null |
| `schedule_resets:` | | (in seconds) How long the game remains open and in the recruiting state, before it closes again (will not close if the game is active). Make sure this is longer than your `countdown_seconds` option. | 60 |

### Game with spectators + an arena
<details>
  <summary>Example</summary>  

```
    games:
      1:
        state_on_startup: RECRUITING
        minimum_players: 5
        maximum_players: 20
        countdown_seconds: 60
        maximum_rounds: 10
        broadcast_winners: true
        reward:
          type: 'item'
         reward: oak_planks, 2
         message: 'You won 2 oak planks'
       arena: true
       arena_options:
         desc_option: chat
         spectators: true
         holo_location:
           world: null
           x: null
           y: null
           z: null
         spawn_point:
           world: world
           x: -50
           y: 64
           z: 64
           yaw: -180
           pitch: 0
```  

| Field | Limitations | Description | Default |
| ----- | ----- | ----- | ----- |
| `desc_option:` | `chat`, `hologram`, `both` | Choose which format you want the game description to be displayed | `chat` |
| `spectators:` | boolean | If you want eliminated players to be able to spectate | false |
| `holo_location:` |  | The location you want the hologram to be displayed (This will only work if the `desc_option` is set to `hologram` or `both` | null |
| `spawn_point` |  | The location you want players to teleport to upon joining the game | null |
</details>

### Game with scheduler
<details>
  <summary>Example</summary>  

```
    games:
      1:
        state_on_startup: RECRUITING
        minimum_players: 5
        maximum_players: 20
        countdown_seconds: 60
        maximum_rounds: 10
        broadcast_winners: true
        reward:
          type: 'permission'
         reward: example.fly
         message: '&aYou won the ability to fly'
       arena: true
       schedule_delay: 600
       schedule_resets: 240

```

| Field | Limitations | Description | Default |
| ----- | ----- | ----- | ----- |
| `schedule_delay:` |  | How long to wait before the game is opened (in seconds). This only works when the arena option is false | null |
| `schedule_resets:` | | (in seconds) How long the game remains open and in the recruiting state, before it closes again (will not close if the game is active). Make sure this is longer than your `countdown_seconds` option. | 60 |
| `arena:` | boolean | This must be false for the scheduler settings to take effect | false |
</details>

### Game with an arena + hologram
<details>
  <summary>Example</summary>  

```
    games:
      1:
        state_on_startup: RECRUITING
        minimum_players: 5
        maximum_players: 20
        countdown_seconds: 60
        maximum_rounds: 10
        broadcast_winners: true
        reward:
          type: 'item'
         reward: apple, 10
         message: '&aYou won &d10 &aApples'
       arena: true
       arena_options:
         desc_option: hologram
         spectators: false
         holo_location:
           world: world
           x: -50
           y: 64
           z: 64
         spawn_point:
           world: world
           x: -50
           y: 64
           z: 64
           yaw: -180
           pitch: 0
```  

| Field | Limitations | Description | Default |
| ----- | ----- | ----- | ----- |
| `desc_option:` | `chat`, `hologram`, `both` | Choose which format you want the game description to be displayed | `chat` |
| `holo_location:` |  | The location you want the hologram to be displayed (This will only work if the `desc_option` is set to `hologram` or `both`) | null |
</details>

# Rewards
    reward:
      type: 'item'
      reward: oak_planks, 2
      message: 'You won 2 oak planks'

| Field | Description |
| ------------- | ------------- |
| `type:` | Enter the type of reward. Valid types: `item`, `currency`, `experience`, `permission`, `command` |
| `reward:` | The reward is different depending on the type, but its basically the field where you define the object you want to give. Read each reward type below, for details on how to format this. |
| `message:` | This is the message that will be sent to the player upon receiving the reward. Remove this field if you dont want a message to be sent |

___
### Currency Reward
| Field | Description |
| ------------- | ------------- |
| `reward:` | Enter the amount of money you want the player to receive. It can be a decimal. |

<details>
  <summary>Example 1</summary>  

```
    reward:
      type: 'currency'
      reward: 10.50
      message: 'You won $10.50'
```
</details>
<details>
  <summary>Example 2</summary>  

```
    reward:
      type: 'currency'
      reward: 1000
      message: 'You won $1000'
```
</details>

___
### Item Reward
| Field | Description |
| ------------- | ------------- |
| `reward:` | Use the format `material, amount`. This can be a single string or a list. See the examples below. |

<details>
  <summary>Example 1</summary>  

```
    reward:
      type: 'item'
      reward: oak_planks, 2
      message: 'You won 2 oak planks'
```
</details>
<details>
  <summary>Example 2</summary>  

```
    reward:
      type: 'item'
      reward:
      - diamond_block, 2
      - iron_block, 4
```
</details>

___
### Experience Reward
| Field | Description |
| ------------- | ------------- |
| `reward:` | Enter the amount of experience levels the player should receive |

<details>
  <summary>Example 1</summary>  

```
    reward:
      type: 'experience '
      reward: 10
      message: 'You won 10 experience levels'
```
</details>

___
### Command Reward
| Field | Description |
| ------------- | ------------- |
| `reward:` | This can be a single string, or a list. Use the `%player%` placeholder to use the players name |

<details>
  <summary>Example 1</summary>  

```
    reward:
      type: 'command'
      reward: "give %player% golden_apple 3"
      message: 'You won 3 gold apples'
```
</details>
<details>
  <summary>Example 2</summary>  

```
    reward:
      type: 'command'
      reward: 
      - "give %player% apple 5"
      - "give %player% gold_block 5"
      message: 'You won some helpful items'
```
</details>

___
### Permission Reward
| Field | Description |
| ------------- | ------------- |
| `reward:` | This can be a single string, or a list. |

<details>
  <summary>Example 1</summary>  

```
    reward:
      type: 'permission'
      reward: permission.one
      message: '&bYou won permission to..'
```
</details>
<details>
  <summary>Example 2</summary>  

```
    reward:
      type: 'permission'
      reward: 
      - permission.one
      - permission.two
      message: '&bYou won some helpful items'
```
</details>