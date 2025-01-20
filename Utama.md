# Item Caster Plugin Dokumentasi(Bahasa Indonesia)

Wiki ini akan menjelaskan bagaimana cara kerja dan kegunaan dari plugin ini seperti Mekanik, Kondisi, Konfigurasi, dan NBT.

Untuk Tutorial Konfigurasi kamu bisa lihat [di sini](https://github.com/Phanisment/Item-Caster/wiki/Konfigurasi).

## Printah(Commands)
Alias dari printah `/itemcaster` adalah sebagai berikut

- `itemcast`
- `icaster`
- `itemc`
- `icast`
- |ic`


> [!NOTE] 
> Jika argument dari command terdapat 2 karakter ini menandakan:
> - `<>`: Menandakan bahwa argumen ini di perlukan dan tidak boleh kosong
> - `[]`: Menandakan bahwa argumen ini tidak perlu di isi dan boleh di biarkan kosong

`/ic reload`
- Untuk memuat ulang Konfigurasi item dan konfigurasi biasa.

`/ic get <id item> [jumlah]`
- Memberi Custom Item dari konfigurasi ke pengirim.

`/ic give <tujuan> <id item> [jumlah]`
- Memberi Custom Item dari konfigurasi ke player yang ingin di tuju dan dapat di atur jumlah nya berapa.

`/ic test <skill> <activator> [-c <jumlah>] [-p <jumlah>]`
- Memberikan item untuk testing skill melewati item untuk argumen `-c` dan `-p` adalah Cooldown dan Power, yang akan menentukan cooldown atau kekuatan dari skill tersebut.

**Alias Perintah(Command Aliases)**
---
Untuk perintah alias tidak akan muncul di tab completion.
- `/ic reload`: `/ic r`
- `/ic get`: `/ic g`
- `/ic test`: `/ic t`

## Izin(Permissions)
`itemcaster.admin` - Izin ini hanya untuk memblokir member dari command admin yang ada di plugin ini.
