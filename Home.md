# Item Caster Wiki's
This wiki explains how the Item Caster plugin works, including its mechanics, conditions, and NBT structure used in the plugin.

## NBT Structure
The NBT data structure used by the plugin is as follows:
```json5
{
  ItemCaster: [
    {skill: "Slash", activator: "left_click", power: 5},
    {skill: "Dash", activator: "right_click"}
  ]
}
```

|Key        |Type  |Description                                                       |Default|
|-----------|------|------------------------------------------------------------------|-------|
|`skill`    |String|The name of the skill to be cast.                                 |       |
|`activator`|String|How the skill is activated (e.g., `left_click`, `right_click`).   |       |
|`power`    |Float |Multiplier for the skill's damage if `poweraffectsdamage` is true.|1.0F   |

## How to Use in Other Plugin
### ItemsAdder Integration
Here’s how to define a custom item with NBT using the ItemsAdder plugin:
```yml
items:
  example:
    displayname: "example"
    nbt: |
      {
        ItemCaster: [
          {skill: "Slash", activator:"left_click"}
        ]
      }
  resource:
    material: STICK
    generate: false
    model: item/example
```