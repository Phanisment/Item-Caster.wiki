# Item Caster Plugin Documentation
This wiki explains how the Item Caster plugin works, including its mechanics, conditions, and NBT structure used in the plugin.

For configuration details, visit the [Configuration Guide](https://github.com/Phanisment/Item-Caster/wiki/Configuration).

## NBT Structure
The NBT data structure used by the plugin is as follows:
```json5
{
  Artifact: [
    {
      skill: "<Mythicmobs Skill Id/Name>",
      activator: "<Activator Id>"
    }
  ]
}
```

|Key        |Type   |Description                                                       |Default|
|-----------|-------|------------------------------------------------------------------|-------|
|`skill`    |String |The name of the skill to be cast.                                 |       |
|`activator`|String |How the skill is activated (e.g. `left_click` or `right_click`)   |       |
|`power`    |Float  |Multiplier for the skill's damage if `poweraffectsdamage` is true.|1.0F   |
|`cooldown` |Integer|The cooldown time in ticks before the skill can be used again.    |       |

## Activator
The Activator defines how a skill is triggered. Below is a list of available activators supported by the plugin:

|Activator    |Description                                  |
|-------------|---------------------------------------------|
|`LEFT_CLICK` |Triggered when the player left-clicks.       |
|`RIGHT_CLICK`|Triggered when the player right-clicks.      |
|`SNEAK`      |Triggered when the player starts sneaking.   |
|`UNSNEAK`    |Triggered when the player stops sneaking.    |
|`ATTACK`     |Triggered when the player attacks an entity. |
|`DAMAGED`    |Triggered when the player takes damage.      |
|`CONSUME`    |Triggered when the player consumes an item.  |
|`BOW_SHOOT`  |Triggered when the player shoots a bow.      |
|`DEATH`      |Triggered when the player dies.              |
|`ITEM_BREAK` |Triggered when the player item is broken.    |
|`DROP`       |Triggered when the player drops an item.     |
|`PICKUP`     |Triggered when the player picks up an item.  |
|`CHANGE_SLOT`|Triggered when the player change hotbar slot.|
|`LOGIN`      |Triggered when the player logs in.           |
|`QUIT`       |Triggered when the player logs out.          |
|`TICK`       |Triggered on every game tick (timed event).  |

## Question & Answer

- Q: How do I give an item with specific NBT?
- A: Use the following command:
```
/give @s stone_sword{Artifact:[{skill:"Slash", activator:"left_click"}]}
```

---

- Q: How can I add more than one skill?
- A: You can add multiple skills as shown below:
```
/give @s stone_sword{
  Artifact: [
    {skill: "Slash", activator: "left_click"},
    {skill: "Dash", activator: "right_click"}
  ]
}
```

---

- Q: ...
- A: ?

## Commands & Permission