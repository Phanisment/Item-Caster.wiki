# Older Version
This Only explain what change for configuration structure and nbt structure.

This section will stop updating on specific version like 1.2 maybe?

# Version 1.0-Beta
Link: https://github.com/Phanisment/Item-Caster/tree/0.1-beta

> [!CAUTION]
> Not recommended to use because has lot of bug.
> But if you want to use it, use it carefully

For full explantation, [in here](https://github.com/Phanisment/Item-Caster/tree/d36358b30eb27344487a6e30683a018c80ed9026).

## Version 1.0.1
Link: https://github.com/Phanisment/Item-Caster/tree/1.0.1

### Nbt Structure
```yml
{
  Artifact: [
    {skill:"<mythicmobs skill name", activator:"<activator>", cooldown:<number>, power:<number>}
  ]
}
```

### Activator
|Activator|Description|
|---------|-----------|
|`LEFT_CLICK`|Activated when the player left-clicks.|
|`RIGHT_CLICK`|Activated when the player right-clicks.|
|`SNEAK`|Activated when starting to sneak.|
|`UNSNEAK`|Activated when stopping to sneak.|
|`ATTACK`|Triggered by attacking an entity.|
|`DAMAGED`|Triggered when taking damage.|
|`CONSUME`|Triggered when consuming an item.|
|`BOW_SHOOT`|Triggered when shooting with a bow.|
|`DEATH`|Triggered when the player dies.|
|`DROP`|Triggered when dropping an item.|
|`PICKUP`|Triggered when picking up an item.|
|`TICK`|Triggered every tick.|

# Version 1.0.2
Link: https://github.com/Phanisment/Item-Caster/tree/1.0.2

## Configuration Structure 
```yml
items:
  <item_id>:
    type: <material>
    nbt: |
      {
        <custom_nbt>
      }
```

## New Activator
|Activator|Description|
|---------|-----------|
|`ITEM_BREAK`|Triggered when an item breaks.|
|`CHANGE_SLOT`|Triggered when changing the hotbar slot.|
|`LOGIN`|Triggered upon player login.|
|`QUIT`|Triggered upon player logout.|

# Version 1.1
Link: https://github.com/Phanisment/Item-Caster/tree/1.1.0

## Configuration Structure
```yml
item:
  <item_id>:
    type: <material>
    lore:
    - <lore>
    options:
      unbreakable: <boolean>
      modeldata: <number>
    attribute:
    - <attribute> <value>
    enchantments:
    - <enchantment> <level>
    hide_flags:
    - <flag_name>
    abilities:
    - skill: <skill>
      activator: <activator>
      cooldown: <number>
      power: <number>
```

# Version 1.1.1
Link: https://github.com/Phanisment/Item-Caster/tree/1.1.1

## Change Configuration Structure
```yml
attributes:
- <attribute> <value>
```
↓
```yml
attributes:
- <attribute_name> <value> <slot>
```

## Added
`MythicMobs`
```yml
type: mythicmobs:<id>
```

`ItemsAdder`
```yml
type: itemsadder:<namespace>:<id>
```

# Version 1.2
This is lastest Version.