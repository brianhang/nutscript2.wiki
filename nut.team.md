# Description
Team (or factions, jobs, etc...) are an essential part of a roleplay gamemode. NutScript provides an easy way to set up jobs and several functions that make using jobs easier with the job library.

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
|[[nut.team.register]]|Stores a `table` containing team information.|
|[[nut.team.registerClass]]|Stores a `table` containing class information.|

# Extensions
|Name|Description|
|---|---|
|[[Character:setTeam]]|Gives a character a given amount of money.|
|[[Character:getTeam]]|Returns which team the player belongs to.|
|[[Character:setClass]]|Sets a character's class within a team.|
|[[Character:getClass]]|Returns the team class that a character belongs to.|