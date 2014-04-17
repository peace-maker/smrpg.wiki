# Public chat commands
## Core commands in smrpg.smx
### rpg / rpgmenu
Opens the main rpg menu which gives access to all the other features.

### rpgrank [#userid|steamid|name]
Prints the rpg stats and rank of yourself if no argument is given or of the target player in chat.

### rpginfo [#userid|steamid|name]
Opens a menu with a list of all purchased upgrades of a player (or yourself)

### rpgtop10
Opens a menu with the top 10 RPG players on the server ordered by highest level and highest experience.

### rpgnext
Shows the next few ranked players ahead and behind you in the ranking.

### rpgsession
Shows your current session stats:
* How long you've been playing
* How your level changed during this session
* How much experience you got
* How your credits changed relative to the start of the session
* List of last 50 reasons you got experience for! See [rpgexp](#rpgexp)

### rpghelp
Opens the help menu accessible through the rpgmenu directly.
Contains a list of all upgrades. When selecting one, you'll get a more detailed description of it in the chat.

### rpgexp
Opens a list with the last 50 reasons you got experience for (amount can be changed by convar). Here you can check what that last kill earned you or why you didn't level up yet.
The menu looks like:
  45 exp. for killing Ivan
  123 exp. for winning the round
  9 exp. for hurting Alfred

## Gifting command in smrpg_gifting.smx
### rpggift <#userid|steamid|name> <credits>
Give your credits to some other player as a present.

