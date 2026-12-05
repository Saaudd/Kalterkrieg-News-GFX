# HOI4 Newspaper Event UI

Mod antarmuka (*interface*) untuk **Hearts of Iron IV** yang mengganti tampilan *news event* (koran) dan jendela laporan event bawaan game menggunakan aset koran dari mod **Kalterkrieg**.

## Isi Mod
- `interface/eventwindow.gui` — Tata letak jendela event (`EventWindow`, `EventWindow_News`, dll).
- `interface/eventwindow.gfx` — Definisi *sprite* yang sudah dibersihkan dari dependensi mekanik khusus Kalterkrieg (`war_escalation_level`).
- `gfx/interface/` — Tekstur kertas koran, tombol opsi, dan bingkai laporan event (`.png`).

## Cara Memasang
1. Unduh atau *clone* repositori ini.
2. Salin isi folder mod ke direktori mod HOI4:
   `Documents/Paradox Interactive/Hearts of Iron IV/mod/<nama_folder_mod>/`
3. Pastikan file `.mod` di luar folder mengarah ke direktori tersebut dengan `supported_version` yang sesuai dengan versi game yang terpasang.
4. Aktifkan mod pada Playset di **HOI4 Launcher**, lalu jalankan game.

## Catatan
- Mod ini mengubah `eventwindow.gui` dan `eventwindow.gfx`, sehingga berpotensi bentrok jika dipakai bersamaan dengan mod lain yang juga memodifikasi tampilan jendela event.
- Font dan file `.dds` pendukung lainnya tetap menggunakan aset bawaan (vanilla) HOI4.

## Kredit
Aset grafis dan tata letak GUI koran berasal dari mod **[Kalterkrieg](https://steamcommunity.com/sharedfiles/filedetails/?id=3265127149)**. Repositori ini hanya mengadaptasi bagian jendela event agar bisa berjalan mandiri (*standalone*).
