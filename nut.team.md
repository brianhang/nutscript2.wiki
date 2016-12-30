# Description
Team (or factions, jobs, etc...) are an essential part of a roleplay gamemode. NutScript provides an easy way to set up jobs and several functions that make using jobs easier with the job library.

By default, teams are loaded in the `teams` folder within a gamemode.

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

TEAM.id = TEAM_POLICE
TEAM.name = "Police Officer"
TEAM.color = Color(50, 50, 255)
```