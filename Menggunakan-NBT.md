Bagain ini akan menjelaskan bagaimana menggunakan nbt dan bukan konfigurasi yang aku buat.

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
      {skill:"Test", activator:"right_click"}
    ]
  }
}
```

Terdapat beberapa argument lagi seperti `cooldown`, `power`, `variable`, dll.

untuk lengkap nya bisa lihat [di sini]().