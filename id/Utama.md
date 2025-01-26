# Item Caster Plugin Dokumentasi(Bahasa Indonesia)

> [!WARNING]
> Di rekomendasikan untuk membaca [versi bahasa umum](https://github.com/Phanisment/Item-Caster/wiki), di karenakan versi bahasa ini akan sangat telat untuk pembaruan nya.
>
> Namun jika ada orang lain yang mau mentranslate bahasa utama ke bahasa ini, aku akan beri izin.

Wiki ini akan menjelaskan bagaimana cara kerja dan kegunaan dari plugin ini seperti Mekanik, Kondisi, Konfigurasi, dan NBT.

Untuk Tutorial Konfigurasi kamu bisa lihat [di sini](https://github.com/Phanisment/Item-Caster/wiki/Konfigurasi).

## Printah(Commands)
Alias dari printah `/itemcaster` adalah sebagai berikut

- `itemcast`
- `icaster`
- `itemc`
- `icast`
- `ic`


> [!NOTE] 
> Jika argument dari command terdapat 2 karakter ini menandakan:
> - `<>`: Menandakan bahwa argumen ini di perlukan dan tidak boleh kosong
> - `[]`: Menandakan bahwa argumen ini tidak perlu di isi dan boleh di biarkan kosong

`/ic reload`
- Untuk memuat ulang Konfigurasi item dan konfigurasi biasa.

`/ic get <item> [jumlah]`
- Memberi Custom Item dari konfigurasi ke pengguna.

`/ic give <player> <item> [jumlah]`
- Memberi Custom Item dari konfigurasi ke player yang ingin di tuju dan dapat di atur jumlah nya berapa.

`/ic test <skill> <activator> [-c <jumlah>] [-p <jumlah>] [-v <key>:<value>]`
- Memberikan item untuk testing skill melewati item untuk argumen `-c`, `-p`, dan `-v`. adalah Cooldown, Power dan Variabel. yang akan menentukan cooldown atau kekuatan dari skill tersebut.

`/ic hand <set/remove/removeAll> [skill] [activator]`
- Menjalankan Skill MythicMobs tanpa item.

Untuk perintah alias, tidak akan muncul di tab completion.
- `/ic reload`: `/ic r`
- `/ic get`: `/ic g`
- `/ic test`: `/ic t`
- `/ic hand`: `/ic h`

## Izin(Permissions)
`itemcaster.admin`
- Izin ini hanya untuk memblokir member dari command admin yang ada di plugin ini.
