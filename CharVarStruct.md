# Description
A `table` containing information needed to create a new character variable.

# Fields
|Name|Description|
|---|---|
|`default`|The _optional_ default value for this variable.|
|`field`|An _optional_ `string` for the column name in the database that corresponds to this variable.|
|`isConstant`|If `true`, then a setter function is _not_ made for this variable. This also prevents this variable from being used as character information for [[nut.char.insert]].|
|`notNull`|An _optional_ `boolean` for whether or not this variable can be `null` in the database.|
|`onDelete`|An _optional_ server-side `function` that is called when a character has been removed from the database. The only parameter is a `number` that is the deleted character's ID.|
|`onGet`|An _optional_ shared `function` that is called to get the value of the character variable. The parameters are the [[Character|Objects-Character]] followed by varargs.|
|`onGetDefault`|An _optional_ shared `function` that returns the default value for this variable. By default, this `function` returns the `default` field of this structure.|
|`onLoad`|An _optional_ server-side `function` that is called when a character is being loaded from the database. The only parameter is the [[Character|Objects-Character]] object that is being loaded. If this is defined, then the normal loading of the variable is overridden.|
|`onSave`|An _optional_ server-side `function` that is called when this variable is being saved to the database. If set, then the normal saving of the variable is prevented. The only parameter is the [[Character|Objects-Character]] object that is being saved. You can set this to `CHARVAR_NOSAVE` to not save a variable.|
|`onSet`|An _optional_ server-side `function` for what to do when the variable is being changed. The parameters are the [[Character|Objects-Character]] followed by varargs. Return `false` in this function to only run this function when the [[Character|Objects-Character]]'s setter function is called. Return `true` and a value to override what the value will be set to.|
|`onSetup`|An _optional_ server-side `function` that is called when a character is being set up with [[Character:setup]]. The parameters are the [[Character|Objects-Character]] that is being set up and the player that the character is being set up for.|
|`onSync`|An _optional_ server-side `function` that is called before the variable is synchronized to a recipient with [[Character:sync]]. Returning `false` will prevent the normal networking of the variable to occur. The parameters are the [[Character|Objects-Character]] and the `Player` that is the recipient. Note that this is only called if the player is going to be a recipient as determined by the variable replication. For example, setting the replication to `CHARVAR_NONE` will prevent this function from being called.|
|`onValidate`|An _optional_ shared `function` that returns whether or not the given value is acceptable. The second return value can be a `string` to give a reason for why the value is invalid. The parameters for this function is the value to test and the context for the character creation. The context is the same as the context `table` in [[nut.char.create]].|
|`replication`|An _optional_ value for how the values should be networked to players. `CHARVAR_PUBLIC` for networking the variable to everyone. `CHARVAR_PRIVATE` for only networking to the character's owner. `CHARVAR_NONE` for no networking at all. Or, this can be a `function` that takes in the [[Character|Objects-Character]] character and returns a list of players to network to. By default, this is `CHARVAR_PRIVATE`.|

# Notes
* Networking for the variable will still be done even if `onSet` is overwritten. To do your own networking of the variable, set the `replication` to `CHARVAR_NONE` then do your networking in `onSet`.