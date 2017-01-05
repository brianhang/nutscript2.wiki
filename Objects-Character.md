# Description
The `Character` object is used to keep roleplay information together for a player. Roleplay information includes things such as a name, description, model, and money. The `Character` object can be extended with [[nut.char.registerVar]] to hold extra information that your gamemode might need.

# Fields
|Name|Description|
|---|---|
|`owner`|The 64-bit SteamID `string` of the character's owner.|
|`vars`|A `table` containing the values for character variables.|

# Functions
|Name|Description|
|---|---|
|[[Character:ban]]|Prevents a player from using a character for a given amount of time.|
|[[Character:delete]]|Permanently removes the character from existence.|
|[[Character:destroy]]|Removes a character from existence, but the character will still remain in the database.|
|[[Character:getClass]]|Returns the character's class within a team.|
|[[Character:getData]]|Returns a data value for the character.|
|[[Character:getDesc]]|Returns the physical description of a player.|
|[[Character:getID]]|Returns the numeric ID for this character.|
|[[Character:getInv]]|Returns an [[Inventory|Objects-Inventory]] object that belongs to the character.|
|[[Character:getModel]]|Returns the model of a character.|
|[[Character:getMoney]]|Returns the amount of money a player has.|
|[[Character:getName]]|Returns the character's name.|
|[[Character:getPlayer]]|Returns the `Player` that owns the character.|
|[[Character:getTeam]]|Returns which team the character belongs to.|
|[[Character:getVar]]|Returns a temporary variable for the character.|
|[[Character:giveMoney]]|Gives a character a certain amount of money.|
|[[Character:hasMoney]]|Returns whether or not a player has the specified amount of money.|
|[[Character:kick]]|"Ejects" a player from this character.|
|[[Character:save]]|Saves the character data to the database.|
|[[Character:setClass]]|Sets the character's class within a team.|
|[[Character:setData]]|Sets a persistent data value for the character.|
|[[Character:setDesc]]|Sets the character's physical description.|
|[[Character:setInv]]|Sets the [[Inventory|Objects-Inventory]] object that the character owns.|
|[[Character:setModel]]|Sets the character's player model.|
|[[Character:setMoney]]|Sets how much money a player has.|
|[[Character:setName]]|Sets the name of the character.|
|[[Character:setOwner]]|Sets which player owns this character.|
|[[Character:setTeam]]|Sets the character's team.|
|[[Character:setup]]|Sets up the player's appear to reflect the character's.|
|[[Character:setVar]]|Sets a temporary variable for the character.|
|[[Character:sync]]|Networks the character information to client(s).|
|[[Character:takeMoney]]|Removes some money from a character.|
|[[Character:unban]]|Removes the banned status of the character.|

# Notes
* The fields for the `Character` metatable are dynamically set with [[nut.char.registerVar]] so they are not listed.