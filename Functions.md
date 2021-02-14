Here are descriptions for functions used in base.

Names marked with * indicate that this function overwrites base_nextbot entity function or default engine function.
Names marked with SV indicate that this function is server side function.
Names marked with CL indicate that this function is client side function.
Names marked with SH indicate that this function is shared function (server side and client side).

## behaviour.lua
Сontains functions related to behavior.

### *SV NEXTBOT:BehaveStart
Creating behaviour thread using NEXTBOT:BehaviourCoroutine. Also setups task list and default tasks.

### *SV NEXTBOT:BehaveUpdate
This is where bot updating.
Called from engine to process ai logic.

### SV NEXTBOT:BehaviourCoroutine
Override this function to control bot using coroutine type.

Arguments: 0

Returns: 0

### SV NEXTBOT:DisableBehaviour
Decides should behaviour be disabled.

Arguments: 0

Returns: 1
1. bool | Return true to disable.

### SV NEXTBOT:BehaviourThink
Override this function to control bot using think type.

Arguments: 0

Returns: 0

### SV NEXTBOT:BehaviourPlayerControlThink
Override this function to control bot with player.

Arguments: 1
1. Player | Player who controls bot

Returns: 0

### SV NEXTBOT:CapabilitiesAdd
Adds a capability to the bot.

Arguments: 1
1. number | Capabilities to add. See CAP_ Enums.

Returns: 0

### SV NEXTBOT:CapabilitiesClear
Clears all capabilities of bot.

Arguments: 0

Returns: 0

### SV NEXTBOT:CapabilitiesGet
Returns all capabilities including weapon capabilities.

Arguments: 0

Returns: 1
1. number | Capabilities. See CAP_ Enums.

### SV NEXTBOT:CapabilitiesRemove
Removes capability from bot.

Arguments: 1
1. number | Capabilities to remove. See CAP_ Enums

Returns: 0

## cl_playercontrol.lua
Contains functions related to the player's control of the bot (client side).

### CL NEXTBOT:ModifyPlayerControlHUD
Allows modify HUD with bot's info.

Arguments: 4
1. number | X HUD coordinate.
2. number | Y HUD coordinate.
3. number | Width of health bar.
4. number | Height of health bar.

Returns: 1
1. bool | Return true to prevent drawing default HUD.

## drive.lua
Contains functions, that allows to drive (control) bot.

### *SH NEXTBOT:GetEntityDriveMode
Sets right drive mode

### NEXTBOT:ModifyControlPlayerButtons
Allows modify buttons when bot controlled by player.

Arguments: 1
1. number | Buttons from MoveData.

Returns: 1
2. any | Return modified buttons (number) or nil to not change.

