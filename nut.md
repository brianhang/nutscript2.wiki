# nut
The NutScript 2 framework will provide a table called `nut` which holds all of the information for the framework in one place so everything is organized.

# Modules
The features of the NutScript API is separated into modules. These modules perform certain tasks that allow your roleplay gamemode to work.

|Name|Description|
|-------------|-------------|
|[[nut.char]]|A system for storing roleplay information for players.|
|[[nut.chat]]|A system for having different modes of communication.|
|[[nut.config]]|A system for setting up configurations for servers.|
|[[nut.currency]]|A system that allows for currency for characters.|
|[[nut.data]]|Provides an easy way store and access arbitrary data for a server.|
|[[nut.db]]|Provides access to a database for accessing and storing data.|
|[[nut.job]]|A system for having characters separated into certain jobs.|
|[[nut.plugin]]|Handles the loading and use of [[plugins|Plugins]]|
|[[nut.util]]|Provides some utility functions.|

# Objects
NutScript also provides some [[objects|Objects]] that are used around the framework to make life easier by keeping related data together. You may be familiar with objects in Garry's Mod through stuff such as entities or weapons. To understand why we have objects, it is because of [object oriented programming](http://searchsoa.techtarget.com/definition/object-oriented-programming)!

# Hooks
In order to allow further customization, [[hooks|Hooks]] are used. Hooks allow for your own code to be ran when something happens in a clean way, rather than changing the framework itself. You should not need to change the framework code as it may change in the future so your work could be lost.