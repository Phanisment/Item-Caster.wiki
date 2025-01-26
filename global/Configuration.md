This section will explain configuration the plugin.

## File Configuration `config.yml`
```yml
# © Phanisment | 2025
# Thanks for download this plugin, if you has
# questions or error, just ask me in discord.

# Recommend to check the wiki this plugin:
# https://github.com/Phanisment/Item-Caster/wiki

# The prefix message this plugin.
prefix: '<gradient:#62A5DF:#375DB2>ItemCaster</gradient> | '

# You can modify this configuration
# if you want change appearance test item.
item_test:
  item: stick
  displayname: '<white>Test Item</white>'
  modeldata: 1

# If true, will reload the configuration when
# plugin mythicmobs is reload using `/mm reload`.
auto_reload: true

# For further information, see in the wiki.
abilities:
  lore:
  - '<color:#4b287d>{skill}</color> <dark_gray>- {activator} |</dark_gray> <color:#316194>{cooldown}</color>'
```

> [!TIP]
> For create colored text, recommend to use API Adventure. See list all format [in here](https://docs.advntr.dev/minimessage/format).

## Basic Configuration

`prefix`
- For prefix message or other in the plugin.

`test_item`
- This configuration is to change appearance of test item.
- and the item is not only vanilla material. See further more [in here](https://github.com/Phanisment/Item-Caster/wiki/Konfigurasi#jenis-barang)

`auto_reload`
- If true, will automatically relaod when mythicmobs is reloaded with command `/mm reload`.

`abilities`
- Format for description ability in the item.

Available placeholders:
- `{skill}`: Will get the Skill value in the configuration.
- `{activator}`: Will get the Activator value in the configuration.
- `{cooldown}`: Will get the Cooldown value in the configuration.
- `{power}`: Will get the Power value in the configuration.

How to use Variable Placeholder:
- Placeholder Variable is getting variable value in the configuration and placed in the format.

Format: `{var.<variable_name>}` 
- `<variable_name>`: Name of variable.

How to use:
- If you has this configuration on the abilities config
```yml
variable:
  damage: 1
```

Then the placeholder is will like this: `{var.damage}`

With this, the placeholder `{var.damage}` will replaced with value 1 because the configuration is 1.

# Item Configuration 
Structure configuration item will like this.

## File Configuration Location
```
plugins/ItemCaster/items
```

## Rule to Create the Item Name
- Not allowed to use special characters (e.g. `test_file.yml`).
- If the file extension is not `.yml` will not detected.

What you can do with this:
- You can create more than 1 file configuration with item inside it.
- Each file can have more than 1 items.

## Configuration Format
Here the example of configuration structure the item
```yml
items:
  <item_id>:
    type: <item_type>
    display_name: "<display_name>"
    unbreakable: <true_or_false>
    model_data: <model_data_value>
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
    - <attribute_name> <value> <slot>
    hide_flags:
    - <flag_name>
    abilities:
    - skill: <skill_name>
      activator: <activator_id>
      cooldown: <cooldown_in_ticks>
      power: <damage_multiplier>
      signal: <signal_name>
      show_in_lore: <true_or_false>
      show_cooldown: <true_or_false>
      variabel:
        <variabel_name>: <variabel_value>
  <item id>:
    type: <item_type>
```

## Example Configuration
This is example the configuration item.
```yml
items:
  test_item:
    type: stone
    display_name: "Test Item"
    unbreakable: true
    model_data: 1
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
    - attack_speed 6 hand
    hide_flags:
    - HIDE_UNBREAKABLE
    abilities:
    - skill: slash
      activator: left_click
      show_in_lore: true
      variable:
        damage: 4
    - skill: berserk
      activator: damaged
      cooldown: 20
      show_cooldown: true
      power: 2
    - skill: poison
      activator: signal
      signal: "poison"
  other_item:
    type: stone
```

## Explanation the Configuration
- `<item_id>`: Unique id for the item.

- `type`: The type item (e.g. `STONE`, `DIAMOND_SWORD`). See list [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

- `display_name`: Displayed Name of the item.

- `model_id`: The model of item.

- `unbreakable`: Make the item unbreak.

- `lore`: Add description the item.

- `nbt`: Add Custom nbt in the item. [See the nbt wiki](https://minecraft.wiki/w/NBT_format).

- `enchantments`: Add Enchantment item. See list [Enchantment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

- `attributes`: Add custom attributes item. See list [Attribute](https://jd.papermc.io/paper/1.20.6/org/bukkit/attribute/Attribute.html), and [EquipmentSlot](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/EquipmentSlot.html).

- `hide_flags`: Hide the flag at item. See list [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/ItemMeta.html)

- `abilities`: Add skill or abilities in the item. See the details [in here](https://github.com/Phanisment/Item-Caster/wiki/Ability).

# Compatibility
Feature that need other plugin to work.

## Item Type
- `itemsadder`: Use item from ItemsAdder.
- `mythicmobs`: Use item from MythicMobs.

Example Configuration:

`MythicMobs`
```yml
type: mythicmobs:<id>
```

`ItemsAdder`
```yml
type: itemsadder:<namespace>:<id>
```

It will like this:
```yml
items:
  use_mythicmobs_item:
    type: mythicmobs:SkeletonKingSword
  use_itemsadder_item:
    type: itemsadder:_iainternal:icon_search
```