Ini akan menjelaskan bagaimana struktur konfigurasi item dari plugin ini bekerja.

## File Konfigurasi
Konfigurasi ini akan berlokasi di
```
plugins/ItemCaster/items
```

Aturan dari pembuat file nya sebagi berikut:
- Tidak boleh memiliki jarak di setiap nama file nya dan hanya bisa menggunakan `_` ataupun `-`.
- Jika extension file nya bukan `.yml` maka akan tidak akan terdeteksi.

Hal apa saja yang bisa kamu lakukan dengan file ini:
- Kamu bisa membuat lebih dari 1 file konfigurasi
- Setiap file dapat memiliki lebih dari 1 item

## Format Konfigurasi
Di bawah ini adalah struktur konfigurasi item untuk plugin ini.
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
    - <attribute_name> <value> <slot>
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
  <item id>:
    type: <item_type>
```

## Contoh Konfigurasi
Ini adalah contoh dari konfigurasi item.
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
    - attack_speed 6 hand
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
  other_item:
    type: stone
```

