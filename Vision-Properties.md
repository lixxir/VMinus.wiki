# About
Vision properties are simply defined as any property in a Vision File that modifies a property of the feature. E.g. max_damage, has_glint, max_stack_size, etc.

# Item Properties

## Integer Properties
Any property that is a number without a decimal point.

### max_damage
Defines the max damage of an item. Value cannot go below 0.
```json
{
  "items": [
    "#minecraft:tools",
    "minecraft:bow"
  ],
  "max_damage": 512
}
```
_Makes the max_damage of everything in the tools tag as well as the bow have 512 max damage._

### max_stack_size
Defines the max stack size of an item. Value cannot go below 1 or greater than 64.
```json
{
  "item": "minecraft:end_crystal",
  "max_stack_size": 16
}
```
_Makes the max stack size of end crystals 16._

### enchantability
Defines how high quality the enchantments are when enchanting, golden equipment has a value of 25, leather 15, iron 9, and diamond 10. Value cannot go below 0.
```json
{
  "tag": "vminus:armor/diamond",
  "enchantability": 40
}
```
_Makes all diamond armor have an enchantment value of around 40 (super easy to enchant.)_