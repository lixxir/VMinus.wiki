# About [THIS WIKI DOES NOT APPLY TO THE CURRENT VERSION. IGNORE]

**VMinus** is a mod for Minecraft that allows users to extensively modify many of the games features with easy-to-learn config or data JSON files.


# Getting Started

### File Locations

All VMinus files are nicknamed "visions" short for re-visions. Depending on what you are modifying, they are located in different areas. Below is a list of where they can be found:

**FOR CONFIGS:**
* Item visions go in _config/visions/items_
* Block visions go in _config/visions/blocks_
* Entity visions go in _config/visions/entities_
* Effect visions go in _config/visions/effects_
* Enchantment visions go in _config/visions/enchantments_
* Creative Tab visions go in _config/visions/creative_tabs_

**FOR DATAPACKS:**
* Item visions go in _data/visions/items_
* Block visions go in _data/visions/blocks_
* Entity visions go in _data/visions/entities_
* Effect visions go in _data/visions/effects_
* Enchantment visions go in _data/visions/enchantments_
* Creative Tab visions go in _data/visions/creative_tabs_

***

### Creating the File
For this tutorial, we'll be modifying an item, so our first file will go in _config/visions/items_ (if you're using a datapack, it'd be _data/visions/items_). We start by creating a file in that location under the name "test" (or whatever you want to call it) and then it in ".json". With your "test.json" file, you can open it up in any text editor to begin adding properties (however, Visual Studio is recommended as it will correct invalid syntax). 

***

### Deciding what the Vision Applies To
The next step once the file is open, is to decide what we want the vision to apply to. For demonstration, we'll be going with "minecraft:diamond". Once we decide what we want the vision to apply to (in this case minecraft:diamond), we add a new element written as "item":"minecraft:diamond". Your file should look like this:
```json
{
  "item": "minecraft:diamond"
}
```
_For items we do "item", but for blocks it would be "block" and so on._

***

### Defining Vision Properties
Next, we decide what we want to change about the item. In this case we are going to change the "max_damage", "has_glint", and "max_stack_size" properties. All of these properties would be added like so:
```json
{
  "item": "minecraft:diamond",
  "max_damage": 512,
  "has_glint": true,
  "max_stack_size": 1
}
```
_For future reference, "max_stack_size" and "max_damage" are considered integer properties, while "has_glint" is considered a boolean property_

All we do next is run the game, and voila! The diamond now has 512 max damage, shines like it has an enchantment, and has a max stack size of 1. 

If you want to change other properties, check out the other wiki pages on properties, and if you want to change other features like blocks or entities, check out those ones too.

***

### Applying Vision to Multiple Features
Okay, so you got the vision working (hopefully!) and want to apply it to multiple features without repeating code, well you can do that with feature lists. For demonstration, let's say we want the vision to apply to both the diamond and the diamond sword, which would be written as such:

```json
{
  "items": [
    "minecraft:diamond",
    "minecraft:diamond_sword"
  ],
  "durability": 512,
  "has_glint": true,
  "max_stack_size": 1
}
```
The name of the list is simply the plural form of the feature, E.g. "items", "blocks", "entities", etc. To add more entries, you simply just keep adding values inside the list in quotes, and separate them with commas.

That is all for the tutorial. If you wish to add other [Vision Properties](https://github.com/lixxir/VMinus/wiki/Vision-Properties) or look at other more advanced features like conditions, then check out the rest of the wiki!