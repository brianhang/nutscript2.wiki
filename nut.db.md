# Description
This module provides an easy way of persistently storing and accessing information. This is done by using a database powered by either [MySQL](https://en.wikipedia.org/wiki/MySQL) or [SQLite](https://en.wikipedia.org/wiki/SQLite).
* _MySQL_ allows for the database to outside of the server that is running, such as other servers or a website. However, the actual database requires set up so it is not as user friendly. To use a MySQL database, your server needs a binary module since Garry's Mod does not by default include a way of connection to a MySQL database. The two options NutScript provides support for are: [mysqloo](https://facepunch.com/showthread.php?t=1357773) and [tmysql4](https://facepunch.com/showthread.php?t=1442438).
* _SQLite_ can only be used by a single server, so it can not be shared between other servers or a website. However, it is slightly faster and requires no set up.

Since there are different types of databases and different modules for accessing these databases, the `nut.db` module provides a single interface to all of them. So rather than having different code for different situations in your gamemode, you can simple use the functions listed below.

# Fields
|Name|Description|
|---|---|
|`database`|Which database to use within a connection.|
|`hostname`|The location of a database connection.|
|`lastError`|A `string` containing the last SQL error encountered.|
|`module`|Which implementation for the `nut.db` functions will be used.|
|`modules`|A list of different implementations for the `nut.db` functions.|
|`object`|A connection object for accessing a connection to a database.|
|`password`|The corresponding password for the username.|
|`username`|The username for connecting to a database.|

# Functions
|Name|Description|
|---|---|
|[[nut.db.connect]]|Connects to a database.|
|[[nut.db.delete]]|Deletes rows within the given table under given conditions.|
|[[nut.db.escape]]|Makes a string safer for queries.|
|[[nut.db.getInsertID]]|Returns the index of the last inserted row.|
|[[nut.db.insert]]|Inserts given values into the given table.|
|[[nut.db.query]]|Does a raw query to the database.|
|[[nut.db.select]]|Selects given fields in the given table.|
|[[nut.db.toString]]|Converts a value into a string for use in queries.|
|[[nut.db.update]]|Updates certain values in the given table.|

# Notes
* NutScript should automatically create any needed tables within the database for you.
* The following modules are implemented by default: `nut.db.modules.mysqloo`, `nut.db.modules.tmysql4`, and `nut.db.modules.sqlite`.
* The database does not actually connect until plugins are initialized. This is so plugins can have access to the [[DatabaseConnected|Hooks-DatabaseConnected]] and [[DatabaseConnectionFailed|Hooks-DatabaseConnectionFailed]] hooks.