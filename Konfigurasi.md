# Konfigurasi
Hanya menjelaskan Konfigurasi biasa.

`config.yml`
```yml
# © Phanisment | 2025
# Thanks for download this plugin, if you has
# questions or error, just ask me in discord.

prefix: '<gradient:#62A5DF:#375DB2>ItemCaster</gradient> | '

item_test:
  item: stick
  displayname: '<white>Test Item</white>'
  modeldata: 1

abilities:
  lore:
  - ''
  - '<color:#4b287d>{skill}</color> <dark_gray>- {activator} |</dark_gray> <color:#316194>{cooldown}</color> '
  - '<dark_gray>atk:</dark_gray> <color:#c22542>{var.damage}</color>'# 
```

> [!TIP]
> Jika ingin membuat teks berwarna aku saran kan menggunakan format pewarnaan teks dengan memakai api Adventure, kalian bisa lihat apa saja format warna nya [di sini](https://docs.advntr.dev/minimessage/format).
> 
> Teks format ini bisa di gunakan di konfigurasi item juga atau di fitur lain nya.

### prefix
Awalan untuk pesan perintah atau hal lain yang ada di plugin.

### test_item
Konfigurasi untuk mengubah penampilan brang ataupun nama

Konfigurasi ini juga dapat memakai barang di luar dari barang vanilla, lihat [di sini](https://github.com/Phanisment/Item-Caster/wiki/Konfigurasi#jenis-barang) untuk lebih jelas nya.

### abilities
Untuk sekarang hanya untuk menambahkan skill ke deskripsi barang

**Placeholder**

`{skill}`: ini akan mengambil id skill.

`{activator}`: ini akan mengambil aktivator dari skill.

`{cooldown}`: ini akan mengambil cooldown dari skill.

`{power}`: ini akan mengambil kekuatan dari skill.

Untuk ini `{var.<variable_name>}` sedikit berbeda

untuk `<variable_name>` akan mengambil value yang ada di konfigurasi `variable`, misal konfigurasi nya seperti ini

```yml
variable:
  damage: 1
```

maka akan seperti ini `{var.damage}`.

# Barang
Ini akan menjelaskan bagaimana struktur konfigurasi barang dari plugin ini bekerja.

## File Konfigurasi
Konfigurasi ini akan berlokasi di
```
plugins/ItemCaster/items
```

Aturan dari pembuatan file nya sebagi berikut:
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
`<item_id>` 
- Id dari barang tersebut untuk tersebut.

### type 
- Jenis dasar barang (misalnya, `STONE`, `DIAMOND_SWORD`).

Ini untuk list jenis brang yang ada. [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

### displayname:
- Nama yang akan di gunakan oleh barang tersebut.

### lore:
- Menambah certia/deskripsi dari barang.

### nbt:
- Kustom NBT yang akan di tambahkan ke barang tersebut.

Jika kamu tidak tau apa itu nbt kamu bisa lihat [wiki di sini](https://minecraft.wiki/w/NBT_format).

### enchantments:
- Enchantment dari barang tersebut.

Ini adalah list enchantments yang ada. [Enchantment](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

### attributes:
- Menambahkan Kustom attributes yang ada di barang tersebut.

Ini adalah list attributes yang ada. [Attribute](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/attribute/Attribute.html)

Jika kamu memakai perangkat lunak PaperMc maka kamu harus lihat yang ini. [Attribute](https://jd.papermc.io/paper/1.20.6/org/bukkit/attribute/Attribute.html)

### hideflags
- Menyembunyikan Flag yang ada di barang.

### abilities:
- Menambahkan kemampuan di barang tersebut.

# Kompatibel
Ini adalah list fitur yang memerlukan plugin lain untuk bekerja.

## Jenis Barang
Untuk struktur konfigurasi `type`/`item` terdapat prefix yang dapat di gunakan seperti:
- `itemsadder`
- `mythicmobs`

prefix tersebut akan menentukan barang kustom dari plugin lain dan di ubah dengan konfigurasi di plugin ini.

Contoh:

`MythicMobs`
```yml
type: mythicmobs:<id>
```

`ItemsAdder`
```yml
type: itemsadder:<namespace>:<id>
```
