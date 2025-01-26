# Konfigurasi
Dokumentasi ini menjelaskan cara mengkonfigurasi plugin Item Caster.

## File konfigurasi `config.yml`
```yml
# © Phanisment | 2025
# Thanks for download this plugin, if you has
# questions or error, just ask me in discord.

# Recommend to check the wiki this plugin:
# https://github.com/Phanisment/Item-Caster/wiki

# The prefix message this plugin.
prefix: '<gradient:#62A5DF:#375DB2>ItemCaster</gradient> | '

# You can modify this configuration
# if you want change appearance test item.
item_test:
  item: stick
  displayname: '<white>Test Item</white>'
  modeldata: 1

# If true, will reload the configuration when
# plugin mythicmobs is reload using `/mm reload`.
auto_reload: true

# For further information, see in the wiki.
abilities:
  lore:
  - '<color:#4b287d>{skill}</color> <dark_gray>- {activator} |</dark_gray> <color:#316194>{cooldown}</color>'
```

> [!TIP]
> Untuk membuat teks berwarna, disarankan menggunakan API Adventure. Lihat format warna yang tersedia [di sini](https://docs.advntr.dev/minimessage/format).

## Konfigurasi Umum 

`prefix`
- Awalan yang digunakan untuk pesan perintah atau lainnya di plugin ini.

`test_item`
- Konfigurasi untuk mengubah tampilan dan nama item.
- Dapat menggunakan item selain item vanilla. Lihat lebih lanjut [di sini](https://github.com/Phanisment/Item-Caster/wiki/Konfigurasi#jenis-barang)

`auto_reload`
- Jika true, maka akan reload saat plugin mythicmobs reload menggunakan `/mm reload`

`abilities`
- Menambahkan deskripsi kemampuan pada item.
Placeholder yang Tersedia:
- `{skill}`: ini akan mengambil id skill.
- `{activator}`: ini akan mengambil aktivator dari skill.
- `{cooldown}`: ini akan mengambil cooldown dari skill.
- `{power}`: ini akan mengambil kekuatan dari skill.

Cara menggunakan Placeholder Variable:
- Placeholder Variable digunakan untuk mengambil nilai dari konfigurasi variable yang telah ditentukan.

Format: `{var.<variable_name>}` 
- `<variable_name>`: Nama variabel yang akan mengambil nilai dari konfigurasi variable.

Contoh Penggunaan: Jika dalam konfigurasi Anda memiliki entri seperti berikut:
```yml
variable:
  damage: 1
```

Maka placeholder untuk mengambil nilai `damage` adalah: `{var.damage}`

Dengan ini, nilai 1 dari damage akan digunakan di mana pun placeholder `{var.damage}` dipanggil.

# Konfigurasi Item
Struktur konfigurasi item yang digunakan dalam plugin ini.

## Lokasi File Konfigurasi
```
plugins/ItemCaster/items
```

## Aturan Pembuatan File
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
    display_name: "<display_name>"
    unbreakable: <true_or_false>
    model_data: <model_data_value>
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
    hide_flags:
    - <flag_name>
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
    unbreakable: true
    model_data: 1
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

## Penjelasan Konfigurasi
- `<item_id>`: ID unik untuk item.

- `type`: Jenis dasar item (misalnya, `STONE`, `DIAMOND_SWORD`). Lihat daftar [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

- `display_name`: Nama yang ditampilkan untuk item.

- `model_data`: Model yang akan di gunakan.

- `unbreakable`: Membuat item tidak bisa hancur.

- `lore`: Menambahkan deskripsi pada item.

- `nbt`: Menambahkan NBT kustom pada item. [Lihat wiki NBT](https://minecraft.wiki/w/NBT_format).

- `enchantments`: Menambahkan enchantment pada item. Lihat daftar [Enchantment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

- `attributes`: Menambahkan atribut kustom pada item. Lihat daftar [Attribute](https://jd.papermc.io/paper/1.20.6/org/bukkit/attribute/Attribute.html), dan [EquipmentSlot](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/EquipmentSlot.html).

- `hide_flags`: Menyembunyikan flag pada item. Lihat daftar [ItemFlag](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/ItemMeta.html)

- `abilities`: Menambahkan kemampuan pada item. Lihat detail nya [di sini]().

# Kompatibilitas
Fitur yang memerlukan plugin lain untuk berfungsi.

## Jenis Item
- `itemsadder`: Menggunakan item dari ItemsAdder.
- `mythicmobs`: Menggunakan item dari MythicMobs.

Contoh Konfigurasi:

`MythicMobs`
```yml
type: mythicmobs:<id>
```

`ItemsAdder`
```yml
type: itemsadder:<namespace>:<id>
```