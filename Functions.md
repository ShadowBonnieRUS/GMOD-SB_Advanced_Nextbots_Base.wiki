Here are descriptions for functions used in base.

Names marked with * indicate that this function overwrites base_nextbot entity function or default engine function.

Names marked with ! indicate that this function is internal function (you can use it, but you should not).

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
Sets right drive mode.

### SH NEXTBOT:ModifyControlPlayerButtons
Allows modify buttons when bot controlled by player.

Arguments: 1
1. number | Buttons from MoveData.

Returns: 1
1. any | Return modified buttons (number) or nil to not change.

## enemy.lua
Contains functions related to enemy handling.

### SV NEXTBOT:SetEnemy
Sets active enemy of bot.

Arguments: 1
1. Entity | Enemy to set.

Returns: 0

### SV NEXTBOT:GetEnemy
Returns active enemy of bot.

Arguments: 0

Returns: 1
1. Entity | Enemy.

### SV NEXTBOT:SetClassRelationship
Sets how bot feels towards entities with that class.

Arguments: 3
1. string | Entities classname.
2. number | Disposition. See D_* Enums.
3. (optional) number | How strong relationship is.

Returns: 0

### SV NEXTBOT:SetEntityRelationship
Sets how bot feels towards entity.

Arguments: 3
1. Entity | Entity to apply relationship
2. number | Disposition. See D_* Enums
3. (optional) number | How strong relationship is.

Returns: 0

### SV NEXTBOT:GetRelationship
Returns how bot feels about this entity.

Arguments: 1
1. Entity | Entity to get disposition from.

Returns: 2
1. number | Priority disposition. See D_* Enums.
2. number | Priority of disposition.

### SV NEXTBOT:EntShootPos
Returns where bot should aim while shooting at this entity. Also used in line of sight tests.

Arguments: 2
1. Entity | Entity to get shoot pos.
2. (optional) bool | Should choose random hitbox to get position.

Returns: 1
1. number | Vector | Position where we should aim.

### SV NEXTBOT:CanSeePosition
Line of sight test. Returns should we see that position.

Arguments: 1
1. Vector | Position to test. Can be also Entity, in this case will be used NEXTBOT:EntShootPos position.

Returns: 1
1. bool | Bot see position or not.

### SV NEXTBOT:UpdateEnemyMemory
Updates bot's memory of this enemy.

Arguments: 2
1. Entity | Enemy to update.
2. Vector | Position where bot see enemy.

Returns: 0

### SV NEXTBOT:ClearEnemyMemory
Clears bot memory of this enemy.

Arguments: 1
1. (optional) Entity | enemy | Enemy to clear memory of. If unset, will be used NEXTBOT:GetEnemy 

Returns: 0

### SV NEXTBOT:FindEnemies
Finds all enemies that can be seen from bot position and updates memory.

Arguments: 0

Returns: 0

### SV NEXTBOT:GetKnownEnemies
Returns all entities that in bot's enemy memory.

Arguments: 0

Returns: 1
1. table | Enemies table

### SV NEXTBOT:GetLastEnemyPosition
Returns last updated position of enemy.

Arguments: 1
1. Entity | Enemy to get position.

Returns: 1
1. Vector | Last known position. Returns nil if enemy is not in bot memory.

### SV NEXTBOT:HaveEnemy
Returns if bot have enemy.

Arguments: 0

Returns: 1
1. bool | Bot have enemy or not.

### !SV NEXTBOT:ForgetOldEnemies
Clears bot memory from enemies that not valid, not updating very long time or not should be enemy.

Arguments: 0

Returns: 0

### SV NEXTBOT:ShouldBeEnemy
Returns should bot mark this entity as enemy.

Arguments: 1
1. Entity | Entity to check.

Returns: 1
1. bool | Should be enemy or not.

### SV NEXTBOT:FindPriorityEnemy
Returns highest priority enemy.

Arguments: 0

Returns: 1
1. Entity | Highest priority enemy or NULL.