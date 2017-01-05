# Description
Team (or factions, jobs, etc...) are an essential part of a roleplay gamemode. NutScript provides an easy way to set up jobs and several functions that make using jobs easier with the job library. See the example for all the possible team variables. Note that the only required variables are `TEAM.id`, `TEAM.name`, and `TEAM.color`.

Classes are like teams within teams. Classes need to specify a `CLASS.id`, `CLASS.name`, and `CLASS.team`. Classes have the same extra variables as teams (e.g. health, armor, speed, etc...) as shown in the example below.

By default, teams are loaded in the `teams` folder within a gamemode and classes are loaded in the `classes` folder. When loading teams, a `TEAM` global `table` is created to store team information in. When loading classes, a `CLASS` global `table` is created to store class information in.

Note that teams are loaded before classes.

# Fields
|Name|Description|
|---|---|
|`list`|A list of all set up teams.|
|`classes`|A list of all set up classes for teams.|

# Functions
|Name|Description|
|---|---|
|[[nut.team.load]]|Loads a team from a given path to a file.|
|[[nut.team.loadClass]]|Loads a class for a team from a file.|
|[[nut.team.loadFromDir]]|Loads all teams and classes within the specified directories.|
|[[nut.team.loadout]]|Sets up the loadout for a team member.|

# Extensions
|Name|Description|
|---|---|
|[[Character:setTeam]]|Gives a character a given amount of money.|
|[[Character:getTeam]]|Returns which team the player belongs to.|
|[[Character:setClass]]|Sets a character's class within a team.|
|[[Character:getClass]]|Returns the team class that a character belongs to.|

# Example
```lua
-- This example sets up a police team.
-- This is in a file called sh_police.lua located in a gamemode's teams folder.
TEAM_POLICE = 2

-- A numeric ID for the team.
TEAM.id = TEAM_POLICE

-- A string containing the name of the team.
TEAM.name = "Police Officer"

-- A color for the team.
TEAM.color = Color(50, 50, 255)

-- A table containing strings of weapons to give to the player on loadout.
TEAM.loadout = {"weapon_pistol", "weapon_rpg"}

-- The health to set the members of the team to when they spawn.
TEAM.health = 125

-- The maximum health for members of this team.
TEAM.maxHealth = 150

-- Armor to set the members of the team to when they spawn.
TEAM.armor = 50

-- A list of models for the team. If an item in the list is a table, the first
-- element should be the model, the second should be the skin, and the third (optional)
-- should be a string to set the bodygroups to where the nth character in the string
-- sets the nth bodygroup to that character value
-- (see http://wiki.garrysmod.com/page/Entity/SetBodyGroups).
TEAM.models = {
    "models/player/police.mdl",
    "models/player/police_fem.mdl"
}

-- What to set the run speed to for the members of this team.
TEAM.runSpeed = 200

-- What to set the walk speed to for the members of this team.
TEAM.walkSpeed = 125

-- A function that gets called when a team member's loadout is done.
function TEAM:onLoadout(client)
    client:EmitSound("npc/metropolice/vo/ten8standingby.wav")
end
```

```lua
-- This example sets up a class within the police team.
CLASS_POLICE_CHIEF = 1

CLASS.id = CLASS_POLICE_CHIEF
CLASS.name = "Police Chief"
CLASS.team = TEAM_POLICE

-- Give the chief extra armor.
CLASS.armor = 100

-- Custom chief model.
CLASS.models = {
    "models/Combine_Super_Soldier.mdl"
}
```