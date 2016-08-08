# Description
This library is a collection of useful functions that are not provided with Garry's Mod by default.

# Functions
|Name|Description|
|---|---|
|[[nut.util.drawBlur]]|Blurs the contents behind a panel.|
|[[nut.util.drawBlurAt]]|Blurs a specific part of the screen.|
|[[nut.util.drawText]]|Draws text with a shadow.|
|[[nut.util.emitQueuedSounds]]|Emits sounds that play after each other.|
|[[nut.util.findPlayer]]|Finds a player by name.|
|[[nut.util.getAddress]]|Returns the IP address of the server as a string.|
|[[nut.util.getAdmins]]|Returns a list of all players that are server administrators.|
|[[nut.util.include]]|Includes a file with handling of the state done for you.|
|[[nut.util.includeDir]]|Includes all files within a directory using [[nut.util.include]].|
|[[nut.util.stringMatches]]|Returns whether or not two strings match.|
|[[nut.util.wrapText]]|Wraps text so it does not pass a certain width.|

# Extensions
|Name|Description|
|---|---|
|[[Entity:blastDoor]]|Creates a dummy door that falls over and hides the real door.|
|[[Entity:getBlocker]]|Returns the entity that is blocking this entity from opening.|
|[[Entity:getDoorPartner]]|Returns the door that is connected to this door.|
|[[Entity:isChair]]|Returns whether or not an entity is a chair.|
|[[Entity:isDoor]]|Returns whether or not an entity is a door.|
|[[Player:isFemale]]|Returns whether or not a player has a female player model.|
|[[Entity:isLocked]]|Returns whether or not an entity is locked.|
|[[Player:doStaredAction]]|Run a function after a player has stared at an entity for a certain amount of time.|
|[[Player:getItemDropPos]]|Returns a position for dropping things in front of a player.|
|[[Player:isStuck]]|Returns whether or not a player is stuck in something.|
|[[Player:isRunning]]|Returns whether or not a player is running.|
|[[Player:requestString]]|Opens a menu that a player can input text in.|
|[[Player:setAction]]|Starts a timed action and notifies the client of the action.|
|[[Player:setRagdolled]]|Sets whether or not a player is turned into a ragdoll.|

# Notes
* This adds the [[ScreenResolutionChanged|Hooks-ScreenResolutionChanged]] hook that is called when the screen resolution has been changed.