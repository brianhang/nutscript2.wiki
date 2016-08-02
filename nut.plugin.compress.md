# Description
```lua
nut.plugin.compress(path)
```
This **server** function is used to convert a folder plugin into an LZMA compressed plugin. The output of this function can be used as input for [[nut.plugin.loadFromData]].

# Parameters
|Name|Description|
|---|---|
|`path`|The string path to where the plugin folder is located.|

# Errors
* `path` is not a string

# Returns
|Name|Description|
|---|---|
|`status`|`true` if the plugin was compressed, `false` otherwise.|
|`result`|If status is `true`, then the result is the compressed plugin data. Otherwise, it is the error message for why compressing the plugin failed.|