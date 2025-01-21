Di bagin ini hanya akan menunjukkan kustom mekanik, drop, dan kondisi. di skill MythicMobs

## Mekanik

|Mekanik|Deskripsi|
|---|---|
|AddEnchantment|Menambahkan Enchantment di item|
|SetItemModel|Mengubah penampilan dari item|
|||

### AddEnchantment
Menambahkan Enchantment di item.

**Attributes**
|Attribute|Alias|Deskripsi|Bawaan|
|---|---|---|---|
|slot|s|Memberitahu slot item apa yang akan di tambahkan enchantment nya|HAND|
|enchantment|enchant, enc, e|Enchantment apa yang akan di gunakan. Lihat daftar [Enchantment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)||
|level|lvl, l|Menentukan level Enchantment|1|

**Example**
```
Skills:
- addEnchantment{s=HAND;e=KNOCKBACK;l=0} @self
```

## Kondisi
