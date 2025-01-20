# Konfigurasi



# Barang
Ini akan menjelaskan bagaimana struktur konfigurasi barang dari plugin ini bekerja.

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
Di bawah ini adalah struktur konfigurasi barang untuk plugin ini.
```yml
items:
  <item_id>:
    type: <item_type>
    displayname: "<display_name>"
    unbreakable: <true_or_false>
    modeldata: <model_data_value>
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
    abilities:
    - skill: <skill_name>
      activator: <activator_id>
      cooldown: <cooldown_in_ticks>
      power: <damage_multiplier>
      show_in_lore: <true_or_false>
      variabel:
        <variabel_name>: <variabel_value>
  <item id>:
    type: <item_type>
```

## Contoh Konfigurasi
Ini adalah contoh dari konfigurasi barang.
```yml
items:
  test_item:
    type: stone
    displayname: "Test Item"
    unbreakable: true
    modeldata: 1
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
    abilities:
    - skill: slash
      activator: left_click
      show_in_lore: true
      variable:
        damage: 4
    - skill: berserk
      activator: damaged
      cooldown: 20
      power: 2
  other_item:
    type: stone
```

## Kegunaan
### <item_id>:
- Id dari item tersebut untuk tersebut.
### type:
- Jenis dasar item (misalnya, `STONE`, `DIAMOND_SWORD`).
### displayname:
- Nama yang akan di gunakan oleh item tersebut.
### lore:
- Menambah lore dari item.
### nbt:
- Custom nbt yang akan di tambahkan ke item tersebut.
### enchantments:
- List dari enchantment dari item tersebut.
### attributes:
- Menambahkan Custom attributes yang ada di item tersebut.
### hideflags
- Menyembunyikan Flag yang ada di item.
### abilities:
- Menambahkan ability di item tersebut.