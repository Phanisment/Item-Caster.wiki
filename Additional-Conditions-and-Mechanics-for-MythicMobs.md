This wiki explains additional conditions and mechanics introduced by the plugin for MythicMobs integration.

## Conditions

|Condition                                                                                   |Type   |Description                        |
|--------------------------------------------------------------------------------------------|-------|-----------------------------------|
|[`AttackCooldown`](https://github.com/Phanisment/Item-Caster/wiki/MythicMob#attack-cooldown)|Boolean|Checks if caster attack is cooldown|

### Attack Cooldown
This condition checks whether the target player's attack is on cooldown or not. If the attack cooldown is active, the condition can trigger specific actions or prevent others.

**Attributes**
- _This condition has no additional attributes._

**Example**
- Here’s an example of how to use the `attackCooldown` condition:
```yml
Conditions:
- attackCooldown: false  # Checks if the player's attack is not on cooldown
```

## Mechanics

|Mechanic|Description|
|--------|-----------|
|        |           |