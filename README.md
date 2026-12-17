# Natzbot

*Disclaimer:* bot ini dibuat memakai Claude Opus 5.5 dengan kontribusi pemilik akun sebesar 40% dan claude 60%, pemilik akun merancang fitur-fitur awal yang nantinya dikembangkan oleh claude, disini kenapa tidak ditambahkan fitur seperti youtube downloader dll, karena pemilik akun menjaga hak cipta konten yang dimiliki orang lain.

***Readme.md dibuat oleh claude***

Bot WhatsApp serba bisa berbasis [Baileys](https://github.com/WhiskeySockets/Baileys) (Node.js), dirancang supaya mudah dipasang di **Termux** (Android) maupun VPS Linux. Berisi **213 perintah** dalam 14 kategori: stiker, efek media, AI, game grup, gacha kartu, keuangan pribadi, alat bantu, info, moderasi grup, sistem limit/premium/sewa, dan lainnya.

![Node](https://img.shields.io/badge/node-%3E%3D20-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Platform](https://img.shields.io/badge/platform-Termux%20%7C%20Linux-lightgrey)

> **Peringatan:** Natzbot memakai library tidak resmi, dan WhatsApp dapat memblokir nomor yang dipakai. Gunakan **nomor cadangan**, jangan nomor utama. Proyek ini tidak berafiliasi dengan WhatsApp/Meta.

## Daftar isi

- [Fitur unggulan](#fitur-unggulan)
- [Persyaratan](#persyaratan)
- [Instalasi di Termux](#instalasi-di-termux)
- [Instalasi di VPS / Linux](#instalasi-di-vps--linux)
- [Login dengan kode pairing](#login-dengan-kode-pairing)
- [Menjalankan 24 jam dengan pm2](#menjalankan-24-jam-dengan-pm2)
- [Konfigurasi](#konfigurasi)
- [Mengaktifkan AI](#mengaktifkan-ai)
- [Mengaktifkan removebg](#mengaktifkan-removebg)
- [Limit, premium, dan sewa grup](#limit-premium-dan-sewa-grup)
- [Daftar perintah](#daftar-perintah)
- [Struktur proyek](#struktur-proyek)
- [Memperbarui bot](#memperbarui-bot)
- [Masalah umum](#masalah-umum)
- [Catatan privasi dan keamanan](#catatan-privasi-dan-keamanan)
- [Layanan pihak ketiga](#layanan-pihak-ketiga)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## Fitur unggulan

| Fitur | Contoh perintah |
|---|---|
| **Stiker**: gambar/video/GIF, stiker teks, meme, ganti nama pack | `!s`, `!ttp`, `!smeme`, `!take` |
| **Efek media**: audio, gambar, dan video lewat ffmpeg | `!tomp3`, `!tovn`, `!bass`, `!blur`, `!tourl` |
| **AI multi-provider** dengan cadangan otomatis (Gemini, Groq, Claude, DeepSeek) | `!ai`, `!ringkas`, `!perbaiki`, `!autoai` |
| **Werewolf**: peran dikirim lewat chat pribadi, malam, siang, voting | `!ww buat`, `!ww mulai` |
| **Family 100, tebak emoji, tic-tac-toe, dan game lain** | `!f100`, `!tebakemoji`, `!ttt` |
| **Gacha kartu**: 40 karakter orisinal dalam 5 tingkat kelangkaan, tukar dan jual kartu | `!gacha`, `!koleksi`, `!tukarkartu` |
| **Hapus background** dan pas foto berlatar merah/biru/putih | `!removebg`, `!removebg merah` |
| **Limit harian, premium berdurasi, dan sewa grup** dengan keluar otomatis | `!limit`, `!premium`, `!sewa` |
| **Moderasi grup**: antilink, antitoxic, welcome, tagall, polling | `!antilink`, `!tagall`, `!poll` |
| **Pribadi & keuangan**: catatan, pengingat, pemasukan/pengeluaran | `!catat`, `!ingatkan`, `!keuangan` |
| **Info & Islami**: cuaca, gempa, kurs, kripto, jadwal sholat, Al-Quran | `!cuaca`, `!sholat`, `!kurs` |
| **Menu bergambar** dengan banner yang bisa diganti | `!menu`, `!setbanner` |

Fitur yang **tidak** ada: pengunduh konten dari YouTube, TikTok, Instagram, Spotify, dan sejenisnya, karena melanggar hak cipta dan ketentuan layanan platform tersebut. Sebagai gantinya ada `!lagu` (pencarian lagu dan tautan resmi), `!tomp3`, `!tovn`, `!tourl`, dan `!short`.

## Persyaratan

- Node.js **20 atau lebih baru**
- `ffmpeg` (untuk stiker dan efek media)
- `git` (opsional, untuk clone)
- Nomor WhatsApp untuk bot (disarankan nomor cadangan)
- Kunci API (opsional): Gemini/Groq untuk AI, remove.bg untuk `!removebg`

## Instalasi di Termux

Pasang Termux dari **F-Droid** atau GitHub Releases (versi Play Store sudah usang). Lalu:

```bash
pkg update -y && pkg upgrade -y
pkg install -y git
cd ~
git clone https://github.com/<username>/natzbot.git
cd natzbot
bash install.sh
nano config.js        # isi nomor owner, simpan: CTRL+X lalu Y lalu Enter
npm start             # login pertama kali
```

> **Jalankan dari folder di `~`**, jangan dari `/sdcard` atau `storage/shared`. Folder penyimpanan bersama tidak mendukung symlink sehingga `npm install` gagal dengan `EACCES`.

Agar Termux tidak dimatikan sistem saat layar mati: jalankan `termux-wake-lock`, dan atur baterai aplikasi Termux ke **Tidak dibatasi** di pengaturan Android.

## Instalasi di VPS / Linux

```bash
sudo apt update && sudo apt install -y git ffmpeg
# pasang Node.js 20+ (misalnya lewat nvm atau paket NodeSource)
git clone https://github.com/<username>/natzbot.git
cd natzbot
npm install
nano config.js
npm start
```

## Login dengan kode pairing

Natzbot masuk lewat **kode pairing**, jadi tidak perlu memindai QR.

1. Jalankan `npm start`. Jika `botNumber` di `config.js` kosong, bot menanyakan nomor bot (format `62...`).
2. Bot menampilkan kode 8 karakter di terminal.
3. Di WhatsApp nomor bot: **Perangkat tertaut** > **Tautkan perangkat** > **Tautkan dengan nomor telepon**, lalu masukkan kodenya.
4. Setelah muncul `Bot tersambung`, tekan `CTRL+C` dan jalankan lewat pm2 (bagian berikut).

Sesi login tersimpan di folder `session/`. Jangan dibagikan: siapa pun yang memilikinya bisa mengendalikan akun bot.

## Menjalankan 24 jam dengan pm2

```bash
npm install -g pm2
pm2 start index.js --name bot
pm2 save
pm2 logs bot
```

| Perintah | Fungsi |
|---|---|
| `pm2 logs bot` | Lihat log (keluar: CTRL+C) |
| `pm2 restart bot` | Restart setelah mengubah config |
| `pm2 stop bot` | Matikan bot |
| `pm2 delete bot` | Hapus dari daftar pm2 |
| `pm2 resurrect` | Nyalakan lagi proses tersimpan (misalnya setelah HP restart) |

Catatan: `pm2 startup` tidak berfungsi di Termux. Setelah HP restart, buka Termux lalu jalankan `pm2 resurrect`. Untuk bot yang benar-benar hidup 24 jam, gunakan VPS.

Jangan menjalankan dua salinan bot dengan sesi yang sama. Hasilnya bentrok dan koneksi terus putus. Jika ragu, jalankan `pm2 delete all` lalu mulai ulang satu proses saja.

## Konfigurasi

Semua pengaturan ada di `config.js` (satu baris per pengaturan). Setelah mengubahnya, jalankan `pm2 restart bot`.

| Pengaturan | Fungsi |
|---|---|
| `botName`, `ownerName` | Nama bot dan owner yang tampil di menu dan kontak |
| `owner` | Daftar nomor owner, format `62...`, contoh `['6281234567890']`. Bisa lebih dari satu |
| `botNumber` | Nomor bot. Kosong berarti ditanya saat login pertama |
| `prefix` | Awalan perintah, contoh `['!', '.', '/']` |
| `packName`, `author` | Nama pack dan author pada stiker |
| `cooldown` | Jeda antarperintah per pengguna (detik) |
| `autoRead` | Tandai pesan sudah dibaca |
| `antiCall` | Tolak telepon otomatis |
| `defaultCity` | Kota bawaan untuk `!sholat`, `!cuaca`, `!prakiraan` |
| `geminiApiKey`, `groqApiKey`, `anthropicApiKey`, `deepseekApiKey` | Kunci API AI |
| `urutanAI` | Urutan AI yang dicoba |
| `modelAI` | Daftar model per AI, dicoba berurutan |
| `removeBgApiKey` | Kunci remove.bg |
| `limitHarian`, `hargaLimit` | Limit harian user gratis dan harga limit tambahan (koin) |
| `fiturPremium` | Perintah khusus premium |
| `infoPremium`, `infoSewa` | Teks harga pada `!premium` dan `!sewa` |
| `modeSewa`, `keluarSaatSewaHabis` | Mode sewa grup dan keluar otomatis saat habis |
| `menuGambar` | Menu dikirim dengan gambar banner |
| `dailyMin`, `dailyMax`, `hargaGacha` | Pengaturan koin harian dan harga gacha |

Jika perintah owner ditolak di dalam grup, kirim `!myid` lalu tambahkan angka ID (LID) yang ditampilkan ke daftar `owner`.

## Mengaktifkan AI

Isi **minimal satu** kunci. Jika satu AI gagal atau kena batas pemakaian, bot otomatis pindah ke AI berikutnya sesuai `urutanAI`.

| Penyedia | Kunci | Biaya |
|---|---|---|
| Google Gemini | [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) | Ada paket gratis |
| Groq | [console.groq.com/keys](https://console.groq.com/keys) | Ada paket gratis |
| Anthropic Claude | [console.anthropic.com](https://console.anthropic.com) | Berbayar |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com) | Berbayar |

1. Isi kunci di `config.js`, misalnya `geminiApiKey: '...'`.
2. `pm2 restart bot`.
3. Dari nomor owner, kirim `!cekai` untuk menguji semua kunci dan model.

Gemini juga bisa membaca gambar (`!ai` sambil mengirim foto). Nama model sering berubah: jika muncul "model not found", perbarui `modelAI` sesuai dokumentasi penyedia. Paket gratis beberapa penyedia dapat memakai data untuk pengembangan produk mereka, jadi jangan kirim data pribadi lewat AI.

## Mengaktifkan removebg

Daftar di [remove.bg/api](https://www.remove.bg/api) (paket gratis 50 foto per bulan), isi `removeBgApiKey`, lalu `pm2 restart bot`. Secara bawaan `!removebg` khusus premium (diatur di `fiturPremium`).

- `!removebg`: PNG transparan
- `!removebg stiker`: jadi stiker
- `!removebg merah` / `biru` / `putih`: pas foto berlatar warna

## Limit, premium, dan sewa grup

- **Limit harian** (`limitHarian`): fitur stiker, media, AI, dan info memakai 1 limit (removebg 3). Limit **hanya terpotong** kalau perintah benar-benar menjalankan pekerjaan, jadi salah ketik atau perintah gagal tidak mengurangi jatah. Reset setiap tengah malam.
- **Beli limit**: `!belilimit 5` memakai koin (harga di `hargaLimit`).
- **Premium**: limit tanpa batas, tanpa jeda antarperintah, dan akses `fiturPremium`. Owner: `!addprem @orang 30h`, `!delprem`, `!listprem`, `!addlimit`.
- **Format durasi**: `30m` menit, `12j` jam, `7h` hari, `2mg` minggu, `1b` bulan, `1t` tahun, `permanen`.
- **Sewa grup**: atur `modeSewa: true` agar bot hanya aktif di grup yang sudah menyewa. Owner: `!addsewa 30h` di dalam grup, atau `!addsewa <tautan grup> 30h` dari mana saja. Bot memberi pengingat H-1 dan keluar otomatis saat masa sewa habis (`keluarSaatSewaHabis`).

## Daftar perintah

Ketik `!menu` untuk daftar kategori, `!menu <kategori>` untuk satu kategori, `!allmenu` untuk semua perintah, dan `!help <perintah>` untuk penjelasan satu perintah. Awalan bawaan: `!`, `.`, dan `/`.

Keterangan ikon: 👑 khusus owner, 💎 bisa dibatasi untuk premium, 👥 hanya di grup, 🛡️ khusus admin grup.

<details>
<summary><b>🏠 UTAMA</b> (9 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!menu` / `!start` `[kategori]` | Menu utama. Per kategori: !menu game |
| `!allmenu` / `!semuamenu` | Semua perintah dalam satu pesan |
| `!help` / `!bantuan` `<perintah>` | Penjelasan satu perintah |
| `!ping` | Cek kecepatan bot |
| `!runtime` / `!uptime` | Lama bot aktif |
| `!owner` | Kontak owner bot |
| `!myid` | Lihat ID WhatsApp kamu |
| `!infobot` / `!botinfo` / `!stats` | Info & statistik bot |
| `!lapor` / `!report` `<pesan>` | Kirim laporan/saran ke owner |

</details>

<details>
<summary><b>💎 LIMIT, PREMIUM & SEWA</b> (5 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!limit` / `!ceklimit` / `!cekprem` | Cek sisa limit & status premium |
| `!belilimit` / `!buylimit` `<jumlah>` | Tukar koin jadi limit tambahan |
| `!premium` / `!prem` | Info & harga premium |
| `!sewa` / `!sewabot` | Info sewa bot untuk grup |
| `!ceksewa` | Cek masa sewa grup ini 👥 |

</details>

<details>
<summary><b>🤖 AI</b> (7 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!ai` / `!tanya` / `!gpt` / `!gemini` `<pertanyaan>` | Tanya AI. Bisa sambil kirim/balas gambar |
| `!autoai` `on/off` | Bot otomatis membalas pakai AI di chat ini |
| `!resetai` / `!lupakan` | Hapus ingatan percakapan AI di chat ini |
| `!ringkas` / `!rangkum` `[teks]` | Ringkas teks panjang (balas pesannya) |
| `!perbaiki` / `!grammar` `<teks>` | Rapikan ejaan & tata bahasa |
| `!statusai` / `!infoai` | Lihat AI yang aktif |
| `!cekai` | Tes semua API key AI (owner) 👑 |

</details>

<details>
<summary><b>🖼️ STIKER</b> (8 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!stiker` / `!sticker` / `!s` / `!sk` `[crop/bulat]` | Gambar/video jadi stiker. Tambah "crop" atau "bulat" |
| `!swm` / `!wm` `pack\|author` | Stiker dengan nama pack sendiri |
| `!take` / `!colong` `pack\|author` | Ganti nama pack stiker yang dibalas |
| `!toimg` / `!toimage` | Stiker jadi gambar |
| `!ttp` / `!stikerteks` `[warna\|]<teks>` | Teks jadi stiker (bisa warna: !ttp merah\|teks) |
| `!stikerkertas` / `!ttp2` `<teks>` | Teks hitam di kertas putih jadi stiker |
| `!smeme` / `!stikermeme` `atas\|bawah` | Gambar + teks atas/bawah jadi stiker meme |
| `!infostiker` / `!getexif` | Lihat nama pack stiker |

</details>

<details>
<summary><b>🎛️ MEDIA & EFEK</b> (26 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!tomp3` / `!toaudio` | Ambil audio dari video/VN jadi MP3 |
| `!tovn` / `!toptt` | Video/audio jadi voice note |
| `!tourl` / `!upload` | Upload media jadi link (berlaku 3 hari) |
| `!bass` | Efek suara: Bass boost (balas audio/VN/video) |
| `!nightcore` | Efek suara: Cepat & nada tinggi (balas audio/VN/video) |
| `!slow` | Efek suara: Pelan (slowed) (balas audio/VN/video) |
| `!fast` | Efek suara: Dipercepat (balas audio/VN/video) |
| `!reverse` | Efek suara: Diputar terbalik (balas audio/VN/video) |
| `!robot` | Efek suara: Suara robot (balas audio/VN/video) |
| `!tupai` | Efek suara: Suara tupai/cempreng (balas audio/VN/video) |
| `!berat` | Efek suara: Suara berat/ngebass (balas audio/VN/video) |
| `!echo` | Efek suara: Efek gema (balas audio/VN/video) |
| `!vibra` | Efek suara: Suara bergetar (balas audio/VN/video) |
| `!8d` | Efek suara: Audio 8D (pakai headset) (balas audio/VN/video) |
| `!radio` | Efek suara: Suara radio/telepon (balas audio/VN/video) |
| `!hitamputih` | Efek gambar: Gambar jadi hitam putih (kirim/balas foto) |
| `!blur` | Efek gambar: Buramkan gambar (kirim/balas foto) |
| `!invert` | Efek gambar: Balik warna gambar (kirim/balas foto) |
| `!mirror` | Efek gambar: Cermin kiri-kanan (kirim/balas foto) |
| `!flip` | Efek gambar: Balik atas-bawah (kirim/balas foto) |
| `!putar` | Efek gambar: Putar 90° (kirim/balas foto) |
| `!sepia` | Efek gambar: Efek foto jadul (kirim/balas foto) |
| `!pixel` | Efek gambar: Efek pixel/sensor (kirim/balas foto) |
| `!terang` | Efek gambar: Lebih terang & cerah (kirim/balas foto) |
| `!hd` | Efek gambar: Perbesar 2x & pertajam (kirim/balas foto) |
| `!removebg` / `!nobg` / `!hapusbg` `[stiker/merah/biru/putih]` | Hapus background foto. Bisa jadi stiker atau pas foto warna |

</details>

<details>
<summary><b>🛠️ ALAT</b> (18 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!kalkulator` / `!calc` / `!hitung` `<soal>` | Kalkulator (+ - x / % ^ dan kurung) |
| `!qr` `<teks/link>` | Bikin kode QR |
| `!shortlink` / `!short` `<url>` | Pendekkan link |
| `!translate` / `!tr` `<kode> <teks>` | Terjemahkan teks (bisa balas pesan) |
| `!tts` / `!suara` `[kode] <teks>` | Teks jadi voice note (bisa pilih bahasa) |
| `!base64` `enc\|dec <teks>` | Encode/decode Base64 |
| `!morse` `<teks/kode>` | Teks ⇄ kode morse |
| `!fancy` / `!gaya` `<teks>` | Ubah teks ke huruf gaya unik |
| `!balik` / `!balikteks` `<teks>` | Balik urutan huruf |
| `!hitungkata` / `!count` `<teks>` | Hitung huruf & kata |
| `!umur` `<tgl-bln-thn>` | Hitung umur dari tanggal lahir |
| `!countdown` / `!hitungmundur` `<tgl-bln-thn> [acara]` | Hitung mundur ke tanggal tertentu |
| `!kalender` / `!calendar` `[bulan] [tahun]` | Kalender bulan ini/tertentu |
| `!password` / `!pass` `[panjang]` | Bikin password acak |
| `!acak` / `!random` `<min> <max>` | Angka acak |
| `!readmore` `atas\|bawah` | Teks dengan "baca selengkapnya" |
| `!konversi` / `!convert` `<angka> <dari> <ke>` | Konversi satuan (panjang, berat, suhu, dll) |
| `!ss` / `!ssweb` `<url>` | Screenshot halaman website |

</details>

<details>
<summary><b>📰 INFO</b> (14 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!cuaca` `[kota]` | Cuaca sekarang |
| `!prakiraan` / `!forecast` `[kota]` | Prakiraan cuaca 3 hari |
| `!gempa` / `!infogempa` | Gempa terkini dari BMKG |
| `!wiki` / `!wikipedia` `<topik>` | Ringkasan Wikipedia |
| `!kurs` `[jumlah] <dari> [ke]` | Kurs mata uang |
| `!crypto` / `!kripto` `<koin>` | Harga kripto (BTC, ETH, dll) |
| `!github` / `!gh` `<username>` | Info akun GitHub |
| `!waktu` / `!jam` | Jam WIB/WITA/WIT |
| `!lagu` / `!carilagu` / `!music` `<judul/penyanyi>` | Cari info lagu + link Spotify/YouTube Music/Apple Music |
| `!anime` `<judul>` | Info anime |
| `!manga` `<judul>` | Info manga |
| `!define` / `!kamusinggris` `<kata>` | Arti kata bahasa Inggris |
| `!negara` / `!country` `<nama negara>` | Info negara |
| `!berita` / `!news` | Berita terkini Indonesia |

</details>

<details>
<summary><b>🕌 ISLAMI</b> (4 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!sholat` / `!jadwalsholat` `[kota]` | Jadwal sholat hari ini |
| `!hijriah` / `!hijri` | Tanggal Hijriah hari ini |
| `!listsurah` / `!daftarsurah` | Daftar 114 surah |
| `!quran` / `!surah` / `!ayat` `<surah> [ayat/ayat-ayat]` | Baca ayat Al-Qur'an + terjemahan |

</details>

<details>
<summary><b>🎮 GAME</b> (12 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!tebakangka` | Tebak angka 1-100 |
| `!mtk` / `!math` `[mudah/sedang/sulit]` | Kuis hitung cepat |
| `!susunkata` | Susun huruf acak jadi kata |
| `!tebakbendera` | Tebak negara dari benderanya |
| `!tekateki` / `!asahotak` | Teka-teki |
| `!tebakibukota` | Tebak ibu kota provinsi/negara |
| `!suit` `batu/gunting/kertas` | Suit lawan bot |
| `!ttt` / `!tictactoe` `@lawan` | Main tic tac toe lawan teman 👥 |
| `!tebakemoji` | Tebak kata/peribahasa dari emoji |
| `!f100` / `!family100` | Tebak jawaban survei bareng-bareng |
| `!nyerah` / `!skip` | Menyerah dari game yang jalan |
| `!ww` / `!werewolf` `[buat/join/mulai]` | Main Werewolf bareng (peran lewat chat pribadi) 👥 |

</details>

<details>
<summary><b>🪙 KOIN & GACHA</b> (12 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!daily` / `!harian` | Ambil koin harian |
| `!koinku` / `!dompet` / `!balance` | Cek jumlah koin |
| `!slot` `<taruhan>` | Main slot pakai koin |
| `!tf` / `!transfer` `@tag <jumlah>` | Kirim koin ke orang lain |
| `!rank` / `!leaderboard` / `!topkoin` | Peringkat koin (di grup: anggota grup) |
| `!gacha` `[10]` | Tarik kartu karakter (1x atau 10x) |
| `!koleksi` / `!kartuku` `[@tag]` | Lihat koleksi kartu |
| `!kartu` / `!lihatkartu` `<nomor/nama>` | Lihat gambar & detail kartu |
| `!daftarkartu` | Semua kartu yang bisa didapat |
| `!jualkartu` `<nomor> [jumlah/semua]` | Jual kartu dobel jadi koin |
| `!tukarkartu` / `!trade` `@tag <kartuku> <kartunya>` | Tawarkan tukar kartu |
| `!topkartu` / `!rankkartu` | Peringkat kolektor kartu |

</details>

<details>
<summary><b>🎉 SERU</b> (27 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!apakah` `<pertanyaan>` | Tanya ya/tidak |
| `!kapan` `<pertanyaan>` | Tanya kapan |
| `!bagaimana` `<pertanyaan>` | Tanya bagaimana |
| `!rate` `<sesuatu>` | Kasih nilai 0-100 |
| `!cekkhodam` / `!khodam` `[nama]` | Cek khodam (bercanda) |
| `!cekganteng` `[nama]` | Cek kegantengan (bercanda) |
| `!cekcantik` `[nama]` | Cek kecantikan (bercanda) |
| `!cekpintar` `[nama]` | Cek kepintaran (bercanda) |
| `!cekbucin` `[nama]` | Cek kebucinan (bercanda) |
| `!cekwibu` `[nama]` | Cek kewibuan (bercanda) |
| `!cekhoki` `[nama]` | Cek hoki hari ini (bercanda) |
| `!jodoh` / `!cekjodoh` / `!ship` `<nama1>\|<nama2>` | Cek kecocokan dua nama |
| `!siapa` `<pertanyaan>` | Pilih acak anggota grup 👥 |
| `!couple` / `!pasangan` | Jodohkan 2 anggota acak 👥 |
| `!top` `<sifat>` | Top 5 acak di grup 👥 |
| `!truth` | Pertanyaan jujur |
| `!dare` | Tantangan |
| `!tod` | Truth atau dare acak |
| `!quotes` / `!quote` / `!motivasi` | Kata-kata motivasi |
| `!gombal` | Kata-kata gombal |
| `!pantun` | Pantun acak |
| `!fakta` | Fakta unik |
| `!dadu` | Lempar dadu |
| `!koin` / `!coin` | Lempar koin |
| `!pilih` `a\|b\|c` | Pilihkan salah satu |
| `!zodiak` `<tgl-bln-thn>` | Zodiak dari tanggal lahir |
| `!weton` `<tgl-bln-thn>` | Cek weton Jawa dari tanggal lahir |

</details>

<details>
<summary><b>📝 PRIBADI & KEUANGAN</b> (13 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!catat` `<teks>` | Simpan catatan |
| `!catatan` / `!notes` | Lihat catatanmu |
| `!hapuscatat` `<nomor/semua>` | Hapus catatan |
| `!ingatkan` / `!remind` `<waktu> <pesan>` | Pengingat. Pakai durasi (30m, 2j) atau jam (07:30) |
| `!listingat` / `!pengingat` | Daftar pengingatmu |
| `!hapusingat` `<nomor>` | Hapus pengingat |
| `!afk` `[alasan]` | Mode AFK (kasih tahu yang nge-tag kamu) |
| `!masuk` / `!pemasukan` `<jumlah> [keterangan]` | Catat pemasukan |
| `!keluar` / `!pengeluaran` `<jumlah> [keterangan]` | Catat pengeluaran |
| `!saldo` / `!keuangan` | Ringkasan keuangan |
| `!laporan` `[bulan] [tahun]` | Laporan keuangan per bulan |
| `!hapustrx` / `!undo` | Hapus transaksi terakhir |
| `!profil` / `!me` / `!profile` | Profil kamu di bot |

</details>

<details>
<summary><b>👥 GRUP</b> (34 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!tagall` / `!semua` `[pesan]` | Tag semua anggota 👥 🛡️ |
| `!hidetag` / `!h` `<pesan>` | Tag semua tanpa terlihat 👥 🛡️ |
| `!tagadmin` / `!panggiladmin` `[pesan]` | Panggil semua admin 👥 |
| `!listadmin` | Daftar admin grup 👥 |
| `!kick` `@tag` | Keluarkan anggota 👥 🛡️ |
| `!add` `<nomor>` | Tambah anggota 👥 🛡️ |
| `!promote` `@tag` | Jadikan admin 👥 🛡️ |
| `!demote` `@tag` | Turunkan admin 👥 🛡️ |
| `!linkgc` / `!linkgrup` | Link undangan grup 👥 |
| `!revoke` / `!resetlink` | Reset link grup 👥 🛡️ |
| `!setnamagc` / `!setname` `<nama>` | Ganti nama grup 👥 🛡️ |
| `!setdesc` / `!setdesk` `<teks>` | Ganti deskripsi grup 👥 🛡️ |
| `!setppgc` / `!setfotogc` | Ganti foto grup (kirim/balas foto) 👥 🛡️ |
| `!tutup` / `!close` | Hanya admin bisa chat 👥 🛡️ |
| `!buka` / `!open` | Semua bisa chat 👥 🛡️ |
| `!infogc` / `!infogrup` | Info & pengaturan grup 👥 |
| `!welcome` `on/off` | Sambutan anggota baru & yang keluar 👥 🛡️ |
| `!setwelcome` `<teks>` | Ubah teks sambutan (@user, @group) 👥 🛡️ |
| `!setbye` `<teks>` | Ubah teks perpisahan 👥 🛡️ |
| `!antilink` `on/off` | Hapus link grup lain (bot harus admin) 👥 🛡️ |
| `!antitoxic` `on/off` | Tegur & hapus kata kasar 👥 🛡️ |
| `!addbadword` / `!tambahkatakasar` `<kata>` | Tambah kata terlarang 👥 🛡️ |
| `!delbadword` / `!hapuskatakasar` `<kata>` | Hapus kata terlarang tambahan 👥 🛡️ |
| `!botmute` `on/off` | Bot diam untuk non-admin di grup ini 👥 🛡️ |
| `!setrules` `<teks>` | Atur peraturan grup 👥 🛡️ |
| `!rules` / `!peraturan` | Lihat peraturan grup 👥 |
| `!warn` `@tag [alasan]` | Beri peringatan (3x = dikeluarkan) 👥 🛡️ |
| `!unwarn` / `!hapuswarn` `@tag` | Hapus peringatan 👥 🛡️ |
| `!cekwarn` `[@tag]` | Cek jumlah peringatan 👥 |
| `!poll` / `!polling` / `!vote` `pertanyaan\|opsi1\|opsi2` | Buat polling 👥 |
| `!del` / `!delete` / `!hapus` | Hapus pesan (balas pesannya) 👥 |
| `!getpp` / `!fotoprofil` `@tag` | Ambil foto profil anggota 👥 |
| `!topchat` / `!aktif` | Anggota paling aktif chat 👥 |
| `!sider` | Anggota yang belum pernah chat (sejak bot masuk) 👥 |

</details>

<details>
<summary><b>👑 OWNER</b> (24 perintah)</summary>

| Perintah | Fungsi |
|---|---|
| `!addprem` `@tag/nomor <durasi>` | Jadikan user premium 👑 |
| `!delprem` `@tag/nomor` | Cabut premium 👑 |
| `!listprem` | Daftar user premium 👑 |
| `!addlimit` `@tag/nomor <jumlah>` | Beri limit tambahan 👑 |
| `!addsewa` `[link] <durasi>` | Aktifkan sewa grup (di grup, atau pakai link) 👑 |
| `!delsewa` `[nomor]` | Hapus sewa grup (di grup, atau nomor dari !listsewa) 👑 |
| `!listsewa` | Daftar grup yang sewa 👑 |
| `!setbanner` | Ganti gambar banner menu (kirim/balas foto) 👑 |
| `!delbanner` | Kembalikan banner menu bawaan 👑 |
| `!self` | Bot hanya merespons owner 👑 |
| `!public` | Bot merespons semua orang 👑 |
| `!ban` `@tag/nomor` | Larang orang memakai bot 👑 |
| `!unban` `@tag/nomor` | Cabut larangan 👑 |
| `!listban` | Daftar orang yang di-ban 👑 |
| `!block` `@tag/nomor` | Blokir nomor di WhatsApp 👑 |
| `!unblock` `@tag/nomor` | Buka blokir 👑 |
| `!join` `<link>` | Masuk grup lewat link 👑 |
| `!leave` / `!keluargrup` | Bot keluar dari grup 👑 👥 |
| `!listgc` / `!daftargrup` | Daftar grup yang diikuti bot 👑 |
| `!setbio` `<teks>` | Ganti bio bot 👑 |
| `!setnamabot` `<nama>` | Ganti nama profil bot 👑 |
| `!setppbot` / `!setfotobot` | Ganti foto profil bot (kirim/balas foto) 👑 |
| `!addkoin` `@tag <jumlah>` | Tambah/kurangi koin orang 👑 |
| `!backup` | Kirim file database ke chat ini 👑 |

</details>

## Struktur proyek

```
natzbot/
├── index.js          # koneksi WhatsApp, pairing, reconnect
├── handler.js        # alur pesan: sewa, moderasi, cooldown, izin, limit, eksekusi
├── config.js         # semua pengaturan
├── commands/         # satu file per kategori perintah
├── lib/
│   ├── core.js       # registry perintah, helper, state
│   ├── ai.js         # AI multi-provider dengan cadangan otomatis
│   ├── media.js      # stiker, efek ffmpeg, kartu, banner
│   ├── limit.js      # perhitungan limit
│   ├── db.js         # database JSON (database.json)
│   ├── gamedata.js   # soal game dan kartu gacha
│   └── ...
├── assets/           # font dan latar banner
├── install.sh        # pemasang untuk Termux
└── update.sh         # pembaruan dari versi lama tanpa login ulang
```

Data pengguna (koin, catatan, pengaturan grup, premium) disimpan di `database.json`, sedangkan sesi login di `session/`. Keduanya sudah masuk `.gitignore`.

### Menambah perintah sendiri

Perintah didaftarkan dengan `cmd()` di salah satu file pada `commands/`:

```js
import { cmd } from '../lib/core.js'

cmd(['halo', 'hai'], { cat: 'utama', desc: 'Menyapa pengguna' }, ({ reply, m }) => {
  return reply(`Halo ${m.pushName}!`)
})
```

Nama pertama adalah nama utama, sisanya alias. Opsi yang tersedia di antaranya `cat` (kategori), `desc`, `use` (contoh argumen), `owner`, `group`, `private`, `admin`, `botAdmin`, dan `limit`. Kalau satu perintah tidak berfungsi, kirim `!help <perintah>`.

## Memperbarui bot

Dari git:

```bash
cd ~/natzbot
git pull
npm install
pm2 restart bot
```

Dari versi lama (bot yang dipasang lewat zip), `update.sh` bisa memindahkan sesi login, database, dan isi `config.js` otomatis:

```bash
cd ~/natzbot
bash update.sh              # mencari bot lama sendiri
bash update.sh ~/folderlama # atau sebut foldernya
```

Folder lama tidak dihapus.

## Masalah umum

| Masalah | Solusi |
|---|---|
| `Cannot find package` / `EACCES` saat `npm install` | Jalankan dari folder di `~`, bukan `/sdcard`, lalu `npm install` ulang |
| Koneksi putus berulang (kode 408) | Biasanya sinyal lemah. Cek internet, pastikan hanya satu salinan bot yang berjalan |
| "Ada bot lain yang jalan dengan sesi yang sama" | `pm2 delete all`, lalu jalankan satu salinan saja |
| Kode pairing gagal | `pm2 stop bot`, `rm -rf session`, `npm start`, pairing ulang |
| `pm2 restart bot` bilang "not found" | Proses belum terdaftar: `pm2 start index.js --name bot` |
| `Init system not found` saat `pm2 save` | Aman diabaikan di Termux |
| AI error | Kirim `!cekai` dari nomor owner untuk melihat kunci atau model yang bermasalah |
| Model AI "not found" | Perbarui nama model di `modelAI` |
| Perintah owner ditolak di grup | Kirim `!myid`, tambahkan angka LID ke `owner` |
| Stiker/efek gagal | `pkg upgrade ffmpeg` (Termux) atau pasang ulang ffmpeg |
| Bot mati setelah Termux ditutup | Pakai `termux-wake-lock`, set baterai Termux ke tidak dibatasi, atau pindah ke VPS |

## Catatan privasi dan keamanan

- Jangan pernah commit `config.js` yang sudah berisi kunci API, `session/`, atau `database.json`. Folder dan berkas tersebut sudah ada di `.gitignore`.
- Jangan membagikan kunci API atau tangkapan layar yang menampilkannya. Jika bocor, buat ulang kuncinya.
- `!tourl` mengunggah berkas ke layanan publik sementara (terhapus setelah 3 hari). Jangan dipakai untuk berkas pribadi.
- Pesan yang dikirim ke `!ai` diteruskan ke penyedia AI yang kamu pilih.
- Werewolf: pemain sebaiknya pernah mengirim pesan pribadi ke bot agar pasti menerima peran.

## Layanan pihak ketiga

Beberapa perintah memanggil layanan publik: Google Gemini, Groq, Anthropic, DeepSeek, remove.bg, wttr.in, BMKG, Aladhan, EQuran.id, CoinGecko, open.er-api.com, iTunes Search, Wikipedia, Jikan, restcountries, dictionaryapi.dev, Google Translate, is.gd, dan litterbox (catbox). Ketersediaan dan batas pemakaian mengikuti masing-masing layanan.

## Kontribusi

Laporan masalah dan pull request dipersilakan. Sebelum mengirim PR:

1. Pastikan `node --check` lolos untuk semua berkas `.js`.
2. Satu perintah satu pekerjaan, dan beri `desc` yang jelas.
3. Jangan menyertakan nomor, kunci API, sesi, atau data pribadi dalam commit.
4. Fitur pengunduh konten yang melanggar hak cipta atau ketentuan layanan tidak akan diterima.

## Lisensi

[MIT](LICENSE). Font kartu dan stiker teks: DejaVu Sans Bold (lisensi bebas, lihat `assets/FONT-LICENSE.txt`). Semua karakter kartu gacha adalah karangan orisinal.
