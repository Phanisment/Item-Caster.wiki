This section explains the details of the `abilities` configuration and its components.

## Basic Configuration

```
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
```

Fields Explanation:
- `skill`: Specifies the MythicMobs skill that will be cast when the ability is triggered.
- `activator`: The event or trigger that activates the skill.
- `cooldown`: Sets a cooldown period for the skill in ticks (1 second = 20 ticks).
- `power`: A multiplier that increases the damage output of the skill.
- `signal`: Used only for the `SIGNAL` activator. This ensures the signal matches before activation.
- `show_in_lore`: Determines whether the skill is displayed in the item's lore (`true` or `false`).
- `show_cooldown`: Displays the remaining cooldown time as an action bar message (`true` or `false`).
- `variable`: A key-value pair to define custom variables for the skill. These variables can be referenced within the MythicMobs skill configuration.

## Variables in MythicMobs
Here’s an example of how variables in the abilities configuration work:

MythicMobs Configuration Example:
```yml
A:
  Skills:
  - msg{m=<skill.var.msg>} @self
```

Corresponding Abilities Configuration:
```yml
abilities:
  variable:
    msg: "HI!"
```

In this example, the variable `msg` is set to `"HI!"`, which will replace `<skill.var.msg>` in the skill.

# Activators
Activators determine the event or condition that triggers the skill. Below is a list of all available activators:

|Activator|Description|
|---------|-----------|
|`LEFT_CLICK`|Activated when the player left-clicks.|
|`RIGHT_CLICK`|Activated when the player right-clicks.|
|`BLOCK_PLACE`|Triggered when placing a block.|
|`BLOCK_DAMAGED`|Triggered when damaging a block.|
|`BLOCK_STOP_DAMAGED`|Triggered when block damage is stopped.|
|`BLOCK_BREAK`|Triggered when breaking a block.|
|`SNEAK`|Activated when starting to sneak.|
|`UNSNEAK`|Activated when stopping to sneak.|
|`TOGGLE_SNEAK`|Triggered when sneaking is toggled.|
|`HOLD_SNEAK`|Triggered when sneaking is held.|
|`DOUBLE_SNEAK`|Triggered by double sneaking.|
|`SPRINT`|Triggered when starting to sprint.|
|`UNSPRINT`|Triggered when stopping a sprint.|
|`TOGGLE_SPRINT`|Triggered when sprinting is toggled.|
|`ATTACK`|Triggered by attacking an entity.|
|`DAMAGED`|Triggered when taking damage.|
|`FALL_DAMAGE`|Triggered by fall damage.|
|`FIRE_DAMAGE`|Triggered by fire damage.|
|`FIRE_TICK_DAMAGE`|Triggered by fire tick damage.|
|`FREEZE_DAMAGE`|Triggered by freezing damage.|
|`LIGHTNING_DAMAGE`|Triggered by lightning damage.|
|`VOID_DAMAGE`|Triggered by void damage.|
|`WITHER_DAMAGE`|Triggered by wither effect damage.|
|`CONSUME`|Triggered when consuming an item.|
|`BOW_SHOOT`|Triggered when shooting with a bow.|
|`DEATH`|Triggered when the player dies.|
|`ITEM_BREAK`|Triggered when an item breaks.|
|`DROP`|Triggered when dropping an item.|
|`PICKUP`|Triggered when picking up an item.|
|`CHANGE_SLOT`|Triggered when changing the hotbar slot.|
|`LOGIN`|Triggered upon player login.|
|`QUIT`|Triggered upon player logout.|
|`FISHING`|Triggered when fishing.|
|`TELEPORT`|Triggered when teleporting.|
|`SIGNAL`|Triggered by signal form mechanic `signal` in MythicMobs.|
|`TICK`|Triggered every tick.|

Use the activator field in the abilities configuration to define one of the activators listed above.