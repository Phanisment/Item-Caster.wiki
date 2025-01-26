Bagain ini akan menjelaskan bagaimana menggunakan nbt dan bukan konfigurasi.

## Struktur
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

Contoh penggunaan nya:
```json5
/give @s stick{
  ItemCaster: {
    Abilities: [
      {skill:"Test", activator:"right_click"},
      {skill:"Slash", activator:"left_click", variable: {damage:1}},
      {skill:"Test", activator:"signal", signal:"Test"}
    ]
  }
}
```

Terdapat beberapa argument lagi seperti `cooldown`, `power`, `variable`, dan `signal`.

`cooldown`
- Untuk mencegah pengaktifan skill berkali-kali dan cooldown ini berbeda dengan cooldown yang ada di skill MythicMobs

`power`
- Di gunakan untuk menambahkan damage ke skill tetapi aku saran kan untuk menggunakan variable saja.

`variable`
- Ini di gunakan untuk menyimpan variable di skill dan dapat digunakan untuk mengubah nilai dari damage atau hal lainya.

`signal`
- jika activator nya adalah `SIGNAL` maka ini akan berguna untuk mengecek apakah signal nya sama atau tidak, jika sama maka akan menjalankan skill nya.

untuk lengkap nya bisa lihat [di sini]().