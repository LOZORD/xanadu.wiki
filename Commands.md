# Commands (in game)

Being a text-based game, Xanadu receives players' gameplay actions via commands (entered in the left-hand text input).

Many commands take parameters or options. For example `:shout [msg]` takes an optional amount (zero or more), for example, if you want your character to shout something (e.g. a sentence). On the other hand `:to <player> <msg>` requires a single player argument and a message argument (one or more words).

The following are possible commands in the game.

## Game Commands

### `look`
### `look [object]`
### `look [direction]`

### Movement Commands

### `go north`
### `go south`
### `go west`
### `go east`

### `evade`

## Attack Commands

### `attack [animal] [weapon] [times]`

### `shoot [animal] [gun] [times]`

### `strike [animal] [melee weapon] [times]`

### `hit [animal] [times]`

## Messaging Commands

### `/t [players...] message`

### `/w [player] message`

### `/s message`

## Meta Commands

### `ready [c[lass]=CLASS_NAME] [a[llegiance]=ALLEGIANCE] [m[odifiers]=number]`

Players are automatically placed in a lobby when they go to the client webpage (assuming the game hasn't started).
The lobby is the default player context where players are free to chat and once they choose a name, may indicate that they are ready to play.

The `ready` command has 3 __optional__ components: players can choose their character class, allegiance, and how many modifiers they want randomly assigned.

If any component is left out, it will default to the following values:
- Class ➡️ Randomly chosen
- Allegiance ➡️ Randomly chosen
- # Modifiers ➡️ Game's default configured minimum number of modifiers (_usually_ 0)

## Miscellaneous Commands

### `taunt`