Note: the `version` configuration is only used internally. It is used to update the configuration file whenever some configuration parameters have changed between mod versions. **DO NOT MODIFY IT!**

## Client configuration (`ibeeditor-client.json`)

### `editorScale`
_Default: `-1`_  

> The GUI scale of the editor. A value of `-1` indicates that the GUI scale used for the editor is the same as the one configured in game.

### `theme`
_Default: `"vanilla"`_  
_Accepted values: `"vanilla"`_

> The theme of the GUI.

### `debugMode`
_Default: `"OFF"`_  
_Accepted values: `"OFF"`, `"HOVER"`, `"FULL"`_

> A debug mode for the GUI, for development purposes only.

### `selectionScreenMaxItems`
_Default: `100`_

> The maximum amount of items shown in a selection screen. For example, when selection an item type, the list will only show the first `N` elements.

## Common configuration (`ibeeditor-common.json`)

### `permissionLevel`
_Default: `0`_  
_Accepted values: between `0` and `4`_ 

> The minimum permission level required for players to have access to the `/ibe` command or to open the editor. Normal players have a permission level of 0, server operators have a permission level of 4. [See this page to learn more about permission levels.](https://minecraft.fandom.com/wiki/Permission_level)

### `creativeOnly`
_Default: `false`_  
_Accepted values: `true`, `false`_

> Only allows players in creative mode to open the editor.
