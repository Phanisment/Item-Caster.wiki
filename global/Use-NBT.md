This section will explain the NBT not the Configuration 

## Structure
```json5
{
  ItemCaster: {
    test_item: <true_or_false>
    Abilities: [
      {...}
    ]
  }
}
```

For `test_item` ignore it, because this is just marking if this item is from test command.

Example:
```json5
/give @s stick{
  ItemCaster: {
    Abilities: [
      {skill:"Example", activator:"right_click"},
      {skill:"Example", activator:"left_click", variable: {damage:1}},
      {skill:"Example", activator:"signal", signal:"Test"},
      {skill:"Example", activator:"damaged", cooldown:400, show_cooldown: true}
    ]
  }
}
```

Have argument like `cooldown`, `power`, `variable`, and `signal`.

`cooldown`
- Make the skill cooldown but the cooldown is deference between this plugin and MythicMobs plugin.

`power`
- Used to multiply mechanic damage but i recommended to just use variable.

`variable`
- Use for save data like string, integer and float and used in the variable placeholder in the MythicMobs configuration, ex: `{var.damage}`.

`signal`
- If the activator is `signal`, this argument will used for equal condition, like if the event signal is `A` and singnal argument is `A` too then the skill is casted.

`show_cooldown`
- Displays the remaining cooldown time as an action bar message (`true` or `false`).

For more detail  see [in here](https://github.com/Phanisment/Item-Caster/wiki/Ability).