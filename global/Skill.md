This section will explain custom Mechanic, Drop, Condition on this plugin for plugin MythicMobs.

## Mechanics

|Mechanic|Description|
|--------|-----------|
|AddEnchantment|Add enchantment in the item|
|SetItemModel|Change the model of item|
|SetItemType|Change the item material|

### AddEnchantment
Add Enchantment in the item.

**Attributes**
|Attribute|Aliases|Description|Default|
|---------|-------|-----------|-------|
|slot|s|What slot will added the enchantment|`HAND`|
|enchantment|enchant, enc, e|What enchant will add in the item. See list [Enchantment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)||
|level|lvl, l|Level the enchantment|`0`|

**Example**
```yml
Skills:
- addEnchantment{s=HAND;e=KNOCKBACK;l=0} @self
```

### SetItemModel
Change Custom Model Data the item or you can change it with ItemsAdder item.

**Attributes**
|Attribute|Aliases|Description|Default|
|---------|-------|-----------|-------|
|slot|s|What slot will change the model|`HAND`|
|modelData|model, data, m, d|Value the model|0|
|item|i|**ItemsAdder required** change item to ItemsAdder item but only the material and CustomModelData||

**Example**
```yml
Skills:
- setitemmodel{m=1} @self # will change/add CustomModelData to the item
- setitemmodel{i=itemsadder:item} @self # will change the item with ItemsAdder item
```

### SetItemType
Change type the item.

**Attributes**
|Attribute|Aliases|Description|Default|
|---------|-------|-----------|-------|
|slot|s|What slot will change the item type|`HAND`|
|type|material, t, m|the material item. see the list [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)||

**Example**
```yml
Skills:
- setitemtype{t=STONE} @self
```

## Drops

## Conditions

|Condition|Type|Description|
|---|---|---|
|AttackCooldown|Entity|Checks if caster attack is cooldown|

### Attack Cooldown
This condition check if player attack cooldown is cooldown or not.

**Attributes**
- _This condition has no additional attributes._

**Example**
```yml
Conditions:
- attackCooldown false  # Checks if the player's attack is not on cooldown
```