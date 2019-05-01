# Opening the editor

There are several ways to open the editor.

* Using the hotkey
* Using the `/ibe` command

## Using the hotkey

The editor can be opened by pressing the _I_ hotkey. This hotkey can be configured in the _Controls_ menu.
After pressing the hotkey,
* If you have a GUI opened and the mouse pointer is over a non-empty slot, opens the item editor for the item in the slot;
* Else, if you are in the world, applies the [world editor algorithm](https://github.com/Franckyi/IBE-Editor/wiki/Using-the-editor#world-editor-algorithm).

## Using the `/ibe` command

The editor can also be opened by entering the `/ibe` command. This command takes an optional parameter to specify which editor you want to open.

After entering the command,
* If you didn't specify the optional parameter, applies the [world editor algorithm](https://github.com/Franckyi/IBE-Editor/wiki/Using-the-editor#world-editor-algorithm);
* If you specified the optional parameter, tries to open the specified editor using the same criteria as the [world editor algorithm](https://github.com/Franckyi/IBE-Editor/wiki/Using-the-editor#world-editor-algorithm) for this editor, or displays an error in the chat when it's not possible to open this editor.

### World editor algorithm
* If you look at an entity, opens the entity editor for this entity;
* Else, if you look at a block, opens the block editor for this block;
* Else, if you have an item in your hand, opens the item editor for this item;
* Else, opens the entity editor for your player entity.

# Using the editor

### Presentation
After opening the editor, you will have this kind of screen, depending on what you wanted to edit [(see _Item Editor_ image)](https://minecraft.curseforge.com/projects/ibe-editor/images).

The editor is divided in two parts : the left part, with the categories, and the right part, with the properties for each category. You can switch category by clicking on the corresponding category name in the left column.
* Clicking on the _Done_ button will apply changes and close the editor.
* Clicking on the _Cancel_ button will close the editor **without applying the changes**.
* Clicking on the _Apply_ button will apply changes and keep the editor open.

### _Reset to default_ button

Most properties display a _Reset to default_ button on the right. It means that it resets the property value to the value that you had the last time you applied changes, or if you didn't apply changes, to the value that you had when you opened the editor. Example :
* I open an item editor. The _count_ is 1. 
* I set the _count_ to 2. 
* I press _Reset to default_ : **the _count_ is back to 1**.
* I set the _count_ to 2. 
* I press _Apply_.
* I set the _count_ to 3. 
* I press _Reset to default_ : **the _count_ is back to 2**.

### _Format_ button

Some properties, like item name, can be formatted with colors, bold, underlined text, etc. When pressing this button, it will append the format character **§** to the text field. Depending on your configuration, it will append the character at the cursor position or at the end of the field [(see Configuration, _appendFormatCharAtCursor_)](https://github.com/Franckyi/IBE-Editor/wiki/Configuration#appendformatcharatcursor). Then, you can add whatever you want after this character to apply text formatting. 

[**For more information about the different color and formatting codes, see this page.**](https://minecraft.gamepedia.com/Formatting_codes)

## [Next : using the clipboard](https://github.com/Franckyi/IBE-Editor/wiki/Using-the-clipboard)