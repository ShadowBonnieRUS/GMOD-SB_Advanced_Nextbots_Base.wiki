Here are descriptions for functions used in base.

Names marked with ✏️ indicate that this function overwrites default base_nextbot entity function.  
Names marked with ⚠️ indicate that this function is internal function (you can use it, but you should not).  
Names marked with 🔹 indicate that this function is server side function.  
Names marked with 🔸 indicate that this function is client side function.  
Names marked with 🔰 indicate that this function is shared function (server side and client side).  
Arguments marked with ⭕ indicate that this argument is optional.

***
# behaviour.lua
Сontains functions related to behavior.
***

### ✏️🔹 NEXTBOT:BehaveStart
Creating behaviour thread using NEXTBOT:BehaviourCoroutine. Also setups task list and default tasks.

### ✏️🔹 NEXTBOT:BehaveUpdate
This is where bot updating.
Called from engine to process ai logic.

### 🔹 NEXTBOT:BehaviourCoroutine
Override this function to control bot using coroutine type.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:DisableBehaviour
Decides should behaviour be disabled.

Arguments: 0  
Returns: 1
1. bool | Return true to disable.

### 🔹 NEXTBOT:BehaviourThink
Override this function to control bot using think type.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:BehaviourPlayerControlThink
Override this function to control bot with player.

Arguments: 1
1. Player | Player who controls bot

Returns: 0

### 🔹 NEXTBOT:CapabilitiesAdd
Adds a capability to the bot.

Arguments: 1
1. number | Capabilities to add. See CAP_ Enums.

Returns: 0

### 🔹 NEXTBOT:CapabilitiesClear
Clears all capabilities of bot.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:CapabilitiesGet
Returns all capabilities including weapon capabilities.

Arguments: 0  
Returns: 1
1. number | Capabilities. See CAP_ Enums.

### 🔹 NEXTBOT:CapabilitiesRemove
Removes capability from bot.

Arguments: 1
1. number | Capabilities to remove. See CAP_ Enums

Returns: 0

***
# cl_playercontrol.lua
Contains functions related to the player's control of the bot (client side).
***

### 🔸 NEXTBOT:ModifyPlayerControlHUD
Allows modify HUD with bot's info.

Arguments: 4
1. number | X HUD coordinate.
2. number | Y HUD coordinate.
3. number | Width of health bar.
4. number | Height of health bar.

Returns: 1
1. bool | Return true to prevent drawing default HUD.

***
# drive.lua
Contains functions, that allows to drive (control) bot.
***

### ✏️⚠️🔰 NEXTBOT:GetEntityDriveMode
Sets right drive mode.

### 🔰 NEXTBOT:ModifyControlPlayerButtons
Allows modify buttons when bot controlled by player.

Arguments: 1
1. number | Buttons from MoveData.

Returns: 1
1. any | Return modified buttons (number) or nil to not change.

# enemy.lua
Contains functions related to enemy handling.

### 🔹 NEXTBOT:SetEnemy
Sets active enemy of bot.

Arguments: 1
1. Entity | Enemy to set.

Returns: 0

### 🔹 NEXTBOT:GetEnemy
Returns active enemy of bot.

Arguments: 0  
Returns: 1
1. Entity | Enemy.

### 🔹 NEXTBOT:SetClassRelationship
Sets how bot feels towards entities with that class.

Arguments: 3
1. string | Entities classname.
2. number | Disposition. See D_* Enums.
3. ⭕ number | How strong relationship is.

Returns: 0

### 🔹 NEXTBOT:SetEntityRelationship
Sets how bot feels towards entity.

Arguments: 3
1. Entity | Entity to apply relationship
2. number | Disposition. See D_* Enums
3. ⭕ number | How strong relationship is.

Returns: 0

### 🔹 NEXTBOT:GetRelationship
Returns how bot feels about this entity.

Arguments: 1
1. Entity | Entity to get disposition from.

Returns: 2
1. number | Priority disposition. See D_* Enums.
2. number | Priority of disposition.

### 🔹 NEXTBOT:EntShootPos
Returns where bot should aim while shooting at this entity. Also used in line of sight tests.

Arguments: 2
1. Entity | Entity to get shoot pos.
2. ⭕ bool | Should choose random hitbox to get position.

Returns: 1
1. number | Vector | Position where we should aim.

### 🔹 NEXTBOT:CanSeePosition
Line of sight test. Returns should we see that position.

Arguments: 1
1. Vector | Position to test. Can be also Entity, in this case will be used NEXTBOT:EntShootPos position.

Returns: 1
1. bool | Bot see position or not.

### 🔹 NEXTBOT:UpdateEnemyMemory
Updates bot's memory of this enemy.

Arguments: 2
1. Entity | Enemy to update.
2. Vector | Position where bot see enemy.

Returns: 0

### 🔹 NEXTBOT:ClearEnemyMemory
Clears bot memory of this enemy.

Arguments: 1
1. ⭕ Entity | enemy | Enemy to clear memory of. If unset, will be used NEXTBOT:GetEnemy 

Returns: 0

### 🔹 NEXTBOT:FindEnemies
Finds all enemies that can be seen from bot position and updates memory.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:GetKnownEnemies
Returns all entities that in bot's enemy memory.

Arguments: 0  
Returns: 1
1. table | Enemies table

### 🔹 NEXTBOT:GetLastEnemyPosition
Returns last updated position of enemy.

Arguments: 1
1. Entity | Enemy to get position.

Returns: 1
1. Vector | Last known position. Returns nil if enemy is not in bot memory.

### 🔹 NEXTBOT:HaveEnemy
Returns if bot have enemy.

Arguments: 0  
Returns: 1
1. bool | Bot have enemy or not.

### ⚠️🔹 NEXTBOT:ForgetOldEnemies
Clears bot memory from enemies that not valid, not updating very long time or not should be enemy.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:ShouldBeEnemy
Returns should bot mark this entity as enemy.

Arguments: 1
1. Entity | Entity to check.

Returns: 1
1. bool | Should be enemy or not.

### 🔹 NEXTBOT:FindPriorityEnemy
Returns highest priority enemy.

Arguments: 0  
Returns: 1
1. Entity | Highest priority enemy or NULL.

***
# init.lua
Default serverside file, includes other files and handles bot settings.
***

### ✏️🔹 NEXTBOT:Initialize
Initializes our bot

### 🔹 NEXTBOT:GetFallDamage
Returns fall damage that should applied to bot.

Arguments: 1
1. number | Fall speed.

Returns: 1
1. number | Fall damage.

### ✏️🔹 NEXTBOT:OnKilled
Initializes death ragdoll and calls hooks.

### ✏️🔹 NEXTBOT:OnInjured
Calls task hooks

### ✏️🔹 NEXTBOT:KeyValue
Handles KeyValue settings

### 🔹 NEXTBOT:GetKeyValue
Returns KeyValue setting value.

Arguments: 1
1. string | Key of setting.

Returns: 1
1. any | Value of setting.

### 🔹 NEXTBOT:SetupDefaultCapabilities
Used to set default capabilities.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:DissolveEntity
Dissolving entity.

Arguments: 1
1. ⭕ Entity | ent | Entity to dissolve. Without this will be used bot entity.

Returns: 0

***
# motion.lua
Contains functions related to bot's movement.
***

### ⚠️🔹 NEXTBOT:SetMotionType
Sets bot motion type.

Arguments: 1
1. number | Motion Type. See SB_ADVANCED_NEXTBOT_MOTIONTYPE_ Enums.

Returns: 0

### ⚠️🔹 NEXTBOT:GetMotionType
Returns bot motion type.

Arguments: 0  
Returns: 1
1. number | Motion Type. See SB_ADVANCED_NEXTBOT_MOTIONTYPE_ Enums.

### ⚠️🔹 NEXTBOT:SetupSpeed
Called to set locomotion desired motion speed сonsidering NEXTBOT:Should* and NEXTBOT:IsCrouching functions.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:GetCurrentSpeed
Returns bot current motion speed.

Arguments: 0  
Returns: 1
1. number | Motion speed.

### 🔹 NEXTBOT:GetDesiredSpeed
Returns bots Locomotion desired speed.

Arguments: 0  
Returns: 1
1. number | Motion speed.

### 🔹 NEXTBOT:IsMoving
Returns bot is moving or not.

Arguments: 0  
Returns: 1
1. bool | Bot is moving.

### ⚠️🔹 NEXTBOT:SetupMotionType
Called to setup motion type сonsidering motion speed and NEXTBOT:IsCrouching.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:SetDesiredEyeAngles
Sets direction where bot want aim. You should use this in behaviour.

Arguments: 1
1. Angle | Desired direction.

Returns: 0

### 🔹 NEXTBOT:GetDesiredEyeAngles
Returns direction where bot want aim.

Arguments: 0  
Returns: 1
1. Angle | Desired direction.

### ⚠️🔹 NEXTBOT:SetupEyeAngles
Aiming bot to desired direction.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:ViewPunch
Performs simple view punch.

Arguments: 1
1. Angle | view punch angles.

Returns: 0

### ⚠️🔹 NEXTBOT:TranslateActivity
Translate ACT_MP_* activity to right activity сonsidering weapon.

Arguments: 1
1. number | Activity to translate.

Returns: 1
1. number | Translated activity.

### ⚠️🔹 NEXTBOT:SetupActivity
Sets right activity to bot.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:DoGesture
Creates gesture animation (e.g. reload animation). Removes previous gesture.

Arguments: 3
1. number | Animation to run. See ACT_* Enums.
2. ⭕ number | Playback rate.
3. ⭕ bool | Should behaviour be stopped while gesture active (like DoPosture).

Returns: 0

### 🔹 NEXTBOT:DoPosture
Creates posture animation (e.g. reload animation). Removes previous posture.  
NOTE: While posture active behaviour will be disabled and activities will not be updated.

Arguments: 4
1. number | Animation to run. See ACT_* Enums. If 2 argument is true, sequence id (also can be string).
2. ⭕ bool | If set, creates sequence with 1 argument id, otherwise gets random weighted sequence to 1 argument activity.
3. ⭕ number | Playback rate.
4. ⭕ bool | If set, disables autokill when sequence has finished.

Returns: 1
1. number | Length of created sequence.

### NEXTBOT:StopGesture
Removes current gesture. Does nothing if gesture not active.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:StopPosture
Removes current posture. Does nothing if posture not active.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:IsGestureActive
Returns whenever we currently playing a gesture or not.

Arguments: 1
1. ⭕ bool | If true, function will return true only if behaviour should be stopped while gesture active.

Returns: 1
1. bool | Gesture active or not.

### 🔹 NEXTBOT:IsPostureActive
Returns whenever we currently playing a posture or not.

Arguments: 0  
Returns: 1
1. bool | Posture active or not.

### ⚠️🔹 NEXTBOT:SetupGesturePosture
Setups gestures and postures. DoGesture and DoPosture do not actually creates animations, because for correctly work it should be done in BehaveUpdate. SetupGesturePosture is called in BehaveUpdate.

Arguments: 0  
Returns: 0

### ✏️⚠️🔹 NEXTBOT:BodyUpdate
Updates animations and activities.

### 🔹 NEXTBOT:ShouldRun
Decides should bot run or not.

Arguments: 0  
Returns: 1
1. bool | Should run or not.

### 🔹 NEXTBOT:ShouldWalk
Decides should bot walk or not.

Arguments: 0  
Returns: 1
1. bool | Should walk or not.

### 🔹 NEXTBOT:ShouldCrouch
Decides should bot crouch or not.

Arguments: 0  
Returns: 1
1. bool | Should crouch or not.

### ⚠️🔹 NEXTBOT:CanStandUp
Can bot stand up from crouch and dont stuck anywhere.

Arguments: 0  
Returns: 1
1. bool | Can stand up or not.

### ⚠️🔹 NEXTBOT:SetupCollisionBounds
Sets collision bounds сonsidering crouch status. Also recreating physics object using new bounds.

Arguments: 0  
Returns: 0

### ⚠️🔹 NEXTBOT:UpdatePhysicsObject
Updates physics object position and angles.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:PhysicsObjectCollide
Called when physics object collides something. Works like ENT:PhysicsCollide.

Arguments: 1
1. table | The collision data.

Returns: 0

### ✏️⚠️🔹 NEXTBOT:OnContact
Used to call NEXTBOT:OnTouch when there is a actual contact.

Arguments: 1
1. Entity | Entity the nextbot came contact with.

Returns: 0

### 🔹 NEXTBOT:OnTouch
Called when bot touches something.

Arguments: 2
1. Entity | Entity that bot touches.
2. table | TraceResult touch data.

Returns: 0

### ⚠️🔹 NEXTBOT:SwitchCrouch
Changes crouch status.

Arguments: 1
1. bool | crouch | Should change from stand to crouch, otherwise change from crouch to stand.

Returns: 0

### 🔹 NEXTBOT:GetCurrentNavArea
Returns current nav area where bot is.

Arguments: 0  
Returns: 1
1. NavArea | Current nav area.

### 🔹 NEXTBOT:GetPath
Returns last PathFollower object used for path finding.

Arguments: 0  
Returns: 1
1. PathFollower | PathFollower object.

### 🔹 NEXTBOT:PathIsValid
Returns whenever our PathFollower object is valid or not.

Arguments: 0  
Returns: 1
1. bool | PathFollower object is valid or not.

### ⚠️🔹 NEXTBOT:NavMeshPathCostGenerator
Used to remove some nav areas from path.

Arguments: 6
1. PathFollower | Path object.
2. NavArea | Current area generating cost to.
3. NavArea | Current area generating cost from.
4. NavLadder | Ladder object.
5. Entity | Elevator entity.
6. number | Distance between areas.

Returns: 1
1. number | New cost for area. -1 to remove area from path.

### 🔹 NEXTBOT:SetupPath
Creates new PathFollower object and computes path to goal. Invalidates old path.

Arguments: 2
1. Vector | Goal position.
2. ⭕ table | Table with options:
* mindist - SetMinLookAheadDistance.
* tolerance - SetGoalTolerance.
* generator - Custom cost generator.
* recompute - recompute path every x seconds.

Returns: 1
1. any | PathFollower object if created successfully, otherwise false.

### ⚠️🔹 NEXTBOT:ComputePath
Computes path to goal.

Arguments: 2
1. Vector | Goal position.
2. ⭕ function | Custom cost generator for A* algorithm.

Returns: 1
1. bool | Path generated succesfully.

### 🔹 NEXTBOT:ControlPath
Moves along path. You should use this to move your bot.

Arguments: 1
1. bool | Should bot look at goal while moving.

Returns: 1
1. any | true on path successfully ended, false on path invalidate or path is invalid, nothing (nil) otherwise.

### ✏️⚠️🔹 NEXTBOT:OnNavAreaChanged
Saving new area as current. Also stops bot if area has NAV_MESH_STOP attribute.

### ⚠️🔹 NEXTBOT:Approach
Moving bot to goal.

Arguments: 1
1. Vector | Goal.

Returns: 0

### 🔹 NEXTBOT:GetPathPos
Returns goal of path.

Arguments: 0  
Returns: 1
1. Vector | Goal position.

### ⚠️🔹 NEXTBOT:MoveAlongPath
Process movement along path.

Arguments: 1
1. bool | Should bot look at goal while moving.

Returns: 1
1. bool | Path was completed right now.

### 🔹 NEXTBOT:Jump
Use this to make bot jump.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:IsJumping
Bot is not on ground because he jump.

Arguments: 0  
Returns: 1
1. bool | Bot jumping.

### ✏️⚠️🔹 NEXTBOT:OnLandOnGround
Some functional with jumps

### 🔹 NEXTBOT:GetFootstepSoundTime
Returns next footstep sound time in ms.

Arguments: 0  
Returns: 1
1. number | Next time for footstep.

### 🔹 NEXTBOT:OnFootstep
Called when footstep sound should be played.

Arguments: 5
1. Vector | Footstep sound position.
2. bool | false - left foot, true - right foot.
3. string | Path to default sound to play.
4. number | Volume of footstep.
5. CRecipientFilter | Decides who can hear footstep.

Returns: 1
1. bool | Should we prevent default sound.

### ⚠️🔹 NEXTBOT:ProcessFootsteps
Called to update footstep data.

Arguments: 0  
Returns: 0

### ⚠️🔹 NEXTBOT:MakeFootstepSound
Creates footstep sound.

Arguments: 2
1. number | Sound volume.
2. ⭕ number | ID of surface property.

Returns: 0

### ✏️⚠️🔹 NEXTBOT:OnStuck
Trying teleport if we stuck

### ✏️⚠️🔹 NEXTBOT:OnUnStuck
Handling OnUnStuck

### 🔹 NEXTBOT:StuckCheckShouldIgnoreEntity
Decides should stuck check ignore entity or not.

Arguments: 1
1. Entity | Entity to check.

Returns: 1
1. bool | Return true to skip entity.

### ⚠️🔹 NEXTBOT:StuckCheck
Updates bot stuck status.

Arguments: 0  
Returns: 0

### 🔹 NEXTBOT:SetHullType
Sets hull type for bot.

Arguments: 1
1. number | Hull type. See HULL_* Enums.

Returns: 0

### 🔹 NEXTBOT:GetHullType
Returns hull type for bot.

Arguments: 0  
Returns: 1
1. number | Hull type. See HULL_* Enums.

### 🔹 NEXTBOT:JumpToPos
Makes bot jump to given position. Jump height depends on height difference of given position and current position.

Arguments: 2
1. Vector | Position to jump to.
2. ⭕ number | Jump height. Default is CLuaLocomotion:GetJumpHeight()
Returns: 0