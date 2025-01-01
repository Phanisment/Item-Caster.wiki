This guide explains the configuration format for the Item Caster plugin, including all supported options and their structures.

## File Configuration 
The configuration files are located in:
```
plugins/ItemCaster/items
```

- You can create multiple configuration files.
- Each file can define multiple items.

## Configuration Format
Below is the general structure for configuring items in the plugin:
```yml
items:
  <item_id>:
    type: <item_type>
    displayname: "<display_name>"
    lore:
    - "<lore_line_1>"
    - "<lore_line_2>"
    nbt: |
      {
        <custom_nbt>
      }
    enchantments:  
    - <enchantment> <level>  
    attributes:
    - <attribute_name> <value>  
    hideflags:
    - <flag_name>
    options:
      modeldata: <model_data_value>
      unbreakable: <true_or_false>
    abilities:
    - skill: <skill_name>
      activator: <activator_id>
      cooldown: <cooldown_in_ticks>
      power: <damage_multiplier>
```

## Example Configuration
Here is an example of a configured item:
```yml
items:
  test_item:
    type: stone
    displayname: "Test Item"
    lore:
    - "This is a test item."
    - "It has custom abilities!"
    nbt: |
      {
        Custom: "CustomData"
      }
    enchantments:
    - sharpness 1
    attributes:
    - attack_speed 6
    hideflags:
    - HIDE_UNBREAKABLE
    options:
      modeldata: 1
      unbreakable: true
    abilities:
    - skill: slash
      activator: left_click
    - skill: berserk
      activator: damaged
      cooldown: 20
      power: 2
```

### Key Definitions
- `<item_id>`: A unique identifier for the item (e.g., `test_item`).
- `type`: The base type of the item (e.g., `stone`, `diamond_sword`).
  - [List all Items](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
- `displayname`: The custom name displayed for the item.
- `lore`: A list of strings representing the item's lore (description).
- `nbt`: Custom NBT data merged into the item.
- `enchantments`: A list of enchantments applied to the item, with their levels (e.g., `sharpness 1`).
  - [List all Enchantments](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)
- `attributes`: Custom attributes for the item, such as attack speed or damage.
  - [List all Attributes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/attribute/Attribute.html)
- `hideflags`: Flags to hide specific item details (e.g., `HIDE_UNBREAKABLE`, `HIDE_ENCHANTMENTS`).
  - [List all Hide Flags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html)
- `options`: Additional item options, such as modeldata or unbreakable.
  - I will add more configuration in this section.
  - [List all Options](https://github.com/Phanisment/Item-Caster/wiki/Configuration-Guide#options-list)
- `abilities`: A list of skills associated with the item, each with an activator, optional cooldown, and damage multiplier.
  - [List all Activator](https://github.com/Phanisment/Item-Caster/wiki#activator)

## Configuration Breakdown
### Enchantments
- Format: `<enchantment> <level>`
- Example:
```yaml
enchantments:
- sharpness 1
- unbreaking 2
```

### Attributes
- Format: `<attribute_name> <value>`
- Example:
```yml
attributes:
- attack_speed 5
- attack_damage 10
```

### Hideflags
- [List all](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html)
- Example:
```yml
hideflags:  
- hide_enchantments
- hide_attributes
```

### Abilities
- Key Options:
  - `skill`: The skill name or ID (from MythicMobs).
  - `activator`: The event triggering the skill (e.g., `left_click`, `damaged`).
  - `cooldown` (optional): The cooldown in ticks before the skill can be reused.
  - `power` (optional): Multiplier for skill damage.
- Example:
```yml
abilities:
- skill: fireball
  activator: right_click
  cooldown: 60
  power: 1.5
- skill: shield
  activator: sneak
```

## Options List

## Mythicmobs & ItemsAdder Item
In version 1.1.1 added support for use other plugin custom item in this plugin.

### MythicMobs:
```yml
items:
  item_id:
    type: mythicmobs:SkeletonKingSword
```

### ItemsAdder:
```yml
items:
  item_id:
    type: itemsadder:<namespace>:<item id>
```

it will be like this
```yml
type: itemsadder:_iainternal:icon_cancel
```