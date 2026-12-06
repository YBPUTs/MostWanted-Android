# Riwayat Update (Changelog) — MostWanted Android, Modded by YBPUT

Daftar lengkap tambahan dan perbaikan **dari Underglow sampai versi terbaru**, diurutkan dari yang paling awal.
🧪 = **Eksperimental**: bisa dipakai, tapi masih diuji dan bisa berubah.

Lapor bug: Telegram **[t.me/ybputs](https://t.me/ybputs)** · Unduh: **[Releases](https://github.com/YBPUTs/MostWanted-Android/releases)**

---

## 1. Underglow, Vinyl Blacklist, dan tab TEST FEATURE

**Tambahan**
- **Underglow** (lampu kolong ala NFSU2), khusus mobil pemain:
  - 13 mode: SOLID, FRONT-REAR, LEFT-RIGHT, 3 COLOR, SPIN 2/3 COLOR, RAINBOW, RAINBOW SPIN, PULSE, FADE 2/3 COLOR, STROBE, POLICE;
  - 3 warna (COLOR, COLOR 2, COLOR 3);
  - SIZE 1–20, BRIGHT 1–10, SPEED 1–10;
  - gaya NEON / LIGHT / SOFT.
- **Vinyl Blacklist**: vinyl mobil rival Blacklist bisa dipasang di mobil sendiri.
- **Tab TEST FEATURE** (di kanan CHEATS) untuk fitur yang masih diuji.

## 2. Pengejaran polisi dan kecepatan

**Tambahan**
- **Speed Boost**: tembus top speed normal.
  - Mode NOS / TANPA NOS.
  - START SPEED, LIMIT, ACCELERATION bisa diketik (1–2000).
- **AI Rubber Banding**: atur kekuatan POLICE, RACERS, dan rival BLACKLIST (EASY / DEFAULT / HARD / EXTREME).
  - POLICE HARD: 1 helikopter mulai heat 2.
  - POLICE EXTREME: 2 helikopter di semua heat, polisi datang lebih cepat.
- 🧪 **Custom Pursuers**: TOTAL (polisi per gelombang, 65535 = tak terbatas), ON ROAD (polisi yang mengejar bersamaan), dan APPLY (berlaku sekarang juga).
- **Instant Backup** (gelombang polisi berikutnya langsung datang) dan **Instant Hiding** (COOLDOWN + tempat sembunyi = langsung lolos), lalu dipindah ke tab CHEATS.

**Perbaikan**
- Game macet saat Bounty melompat ke pengejaran ketika cheat NO POLICE aktif.

## 3. Waktu dan cuaca

**Tambahan**
- **Time of Day**: siklus pagi–siang–sore–malam–tengah malam–subuh.
  - Mode REAL CLOCK (jam HP) atau CUSTOM.
  - Kecepatan 1x, 10x, 30x, 60x, 120x, 240x, dan FREEZE.
  - TIME bisa digeser.
- 🧪 **Weather**:
  - RAIN 10–200% dan WET ROAD (jalan basah);
  - MODE DYNAMIC / SEASON;
  - SEASON: 4 musim, AUTO 4 SEASONS, TROPICAL (Indonesia), MONSOON, DRY SEASON, DESERT, ARCTIC;
  - LIGHTNING (kilat + suara guntur, makin jauh makin pelan), FOG (kabut bergerak), BLOOM.
- 🧪 **FPS Saver** (AUTO / ON): pantulan mobil digambar lebih jarang supaya FPS naik.

**Perbaikan**
- Hujan 3D bawaan game terlalu berat di GPU HP: jumlah partikelnya dibatasi, tetesannya diganti lapisan garis hujan di layar.

## 4. Kamera

**Tambahan**
- **360 Camera**: putar kamera mengelilingi mobil.
  - Mode FREE / AUTO RETURN.
  - Gamepad: stik kanan.
  - Layar sentuh: tombol bulat 360 (geser kiri/kanan = putar, atas/bawah = tinggi kamera, ketuk = kembali).
  - LAYOUT editor untuk memindah tombol, dan SIZE 50–200%.
- Fitur ini dipindah dari TEST FEATURE ke **EXTRA OPTION** setelah stabil.
- **VIEW**: LOW CHASE ala NFS 2015, LOW CLOSE, LOW FAR.
- **SPEED LINES**: garis kecepatan di sisi layar mulai ±80 km/jam.

## 5. Tampilan MOD MENU

**Tambahan**
- Kategori bisa dibuka/tutup (**+ SHOW / - HIDE**) dengan tombol **Back**.
- Tab **SETTING**:
  - MENU SIZE dan MENU THEME (10 tema, termasuk ORANGE dan RAINBOW animasi);
  - MENU MOVE (menu bisa digeser, posisinya disimpan);
  - Control PS 2 for Gamepad;
  - Donasi / Support (QRIS), GitHub, Telegram.
- **PAUSE GAME**: pilih apakah game berhenti saat MOD MENU dibuka.
- Penjelasan (tooltip) untuk setiap baris.
- Tab **MY MUSIC**.

**Perbaikan**
- Crash saat kategori terakhir ditutup.

## 6. Mods Loader: mobil add-on PC

**Tambahan**
- **Install mobil add-on PC** (zip / 7z / rar) gaya Unlimiter, dengan isi:
  - model dan tekstur;
  - part dan body kit dari data Binary;
  - collision dan data CarTypeInfo;
  - script VltEd, termasuk yang ada di luar folder mobil dan pilihan "Install" pada script launcher.
- **Laporan install**: daftar file yang dipakai, dipakai sebagian, atau belum didukung, beserta alasannya. Tombol LIHAT LOG dan SALIN, berwarna dengan latar gelap.
- Log install disimpan di `MostWanted/mods/logs`.
- **Detail add-on (FPS)**: Penuh / Seimbang / Cepat. Mods Loader membuat model jarak jauh (LOD) sendiri bila add-on tidak membawanya.
- **Merek sendiri untuk add-on** (logo CARSELECT_MANUFACTURER dari paket), misalnya FASTFURY dan KOENIGSEGG.
- **Konfigurasi NFS-Ed** dibaca: warna dasar, merek, jenis mobil, nama mobil.
- **Efek posisi model** ikut terbawa: api NOS/knalpot dan cahaya lampu depan/belakang add-on.

**Perbaikan**
- Mobil add-on tanpa data VltEd di folder mobil (ban masuk ke bodi, posisi salah), misalnya FlipCar dan Lancer.
- Add-on yang sangat detail membuat FPS anjlok (3–13 FPS): sekarang mengikuti pilihan Detail add-on.
- Bagian mobil add-on hilang dari jauh karena model jarak jauh tidak ada.
- Warna mobil add-on semua kuning.
- Merek/logo add-on salah.
- Script ganda (VltEd dan OGVI) dalam satu add-on: sekarang yang dipakai versi VltEd.
- Bodi FlipCar hilang saat kamera 360 / Low Chase berputar: model jarak menengah dibuat jauh lebih detail. **Install ulang add-on.**
- Game force close saat start setelah memasang add-on tertentu (misalnya Koenigsegg Agera R Naraya), karena node merek mobil dobel (lapor bila masih terjadi).

## 7. Extra Options (ExOpts) dan versi terbaru

**Tambahan**
- 🧪 **Extra Options (ExOpts)** dari mod PC NFSMW Extra Options:
  - install paket `NFSMW.ExOpts.v10.0.1.1337.zip` lewat Mods Loader;
  - ON / OFF, dan BUAT FILE berisi nilai asli game;
  - editor di Mods Loader dan di MOD MENU > EXTRA OPTION > NFSMW EXTRA OPTIONS;
  - perubahan berlaku sekitar 2 detik setelah Simpan, tanpa keluar game;
  - editor menampilkan nilai yang **sedang dipakai game**;
  - opsi yang dipakai: lap dan lawan Quick Race, Random Race, kepadatan traffic, speedbreaker, kecepatan game, batas pengejaran, dll. (19 opsi).
- **Log force close otomatis**: bila game berhenti tidak normal, log disimpan ke `MostWanted/logs/fc_<tanggal>.log`, lengkap dengan tombol SALIN LOG.
- 🧪 **ON ROAD = angka yang diketik** (versi berikutnya): bila TOTAL dibiarkan DEFAULT, jumlah gelombang ditambah otomatis supaya jumlah polisi di jalan mencapai angka ON ROAD.

**Perbaikan**
- Status ExOpts di Mods Loader tetap "belum dipasang" setelah install: sekarang diperbarui saat kembali ke layar.

---

