# Description
The `Character` object is used to keep roleplay information together for a player. Roleplay information includes things such as a name, description, model, and money. The `Character` object can be extended with [[nut.char.registerVar]] to hold extra information that your gamemode might need.

# Fields
|Name|Description|
|---|---|
|`owner`|The 64-bit SteamID for the player who owns the character.|
|`vars`|A `table` containing character variables that were set up by [[nut.char.registerVar]].|

# Functions
|Name|Description|
|---|---|
|[[Character:ban]]||
|[[Character:delete]]||
|[[Character:kick]]||
|[[Character:save]]||
|[[Character:setClass]]||
|[[Character:setData]]||
|[[Character:setName]]||
|[[Character:setTeam]]||
|[[Character:]]||
