# Kasir_FaraCreative_Rilis

Repo **[2/5]** dari ekosistem Kasir Fara Creative — tempat **rilis APK** diterbitkan supaya aplikasi di HP kasir/owner bisa auto-update.

## Isi repo ini
- Satu GitHub Release dengan tag `app-release` (tag ini selalu DIPAKAI ULANG, bukan bikin tag baru tiap rilis).
- Asset `app-release.apk` — file APK rilis resmi yang terbaru.
- Body/deskripsi release berisi JSON:
  ```json
  {"versionCode": 68, "versionName": "1.13.0", "notes": "...", "mandatory": false}
  ```
  Dibaca aplikasi untuk tahu ada update baru atau tidak, dan wajib (mandatory) atau tidak.

## Siapa yang nulis, siapa yang baca
| | Siapa | Caranya |
|---|---|---|
| **Nulis** (terbitkan rilis baru) | Dev / Claude Code, dari PC | Token khusus publish (scope repo ini + repo source), tidak pernah ada di APK |
| **Baca** (cek update & download) | Aplikasi di HP kasir/owner | Otomatis, **TANPA token** |

## Kenapa repo ini publik
Supaya cek-update dan download APK di HP tidak perlu token sama sekali. Ini aman karena **Android sendiri menolak install APK kalau tanda tangan (signature) beda** dari yang sudah terpasang — jadi walau repo publik, orang lain tidak bisa menyelundupkan APK palsu lewat sini untuk menimpa instalasi yang sudah ada.

## Project terkait
- Source code aplikasi: [Kasir_FaraCreative](https://github.com/FaraCrea/Kasir_FaraCreative) (privat) — lihat `CLAUDE.md` di situ untuk peta lengkap 5 repo yang dipakai ekosistem ini.
