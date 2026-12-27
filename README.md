<p align="center"><img src="images/demo-id.gif" width="800" alt="Demo DeckPad: pencet tombol di HP, komputer langsung bereaksi, lalu mengizinkan agent coding dari HP"></p>

<p align="center">
<a href="../../releases/latest"><img alt="Versi terbaru" src="https://img.shields.io/badge/versi-0.4.0-FF684D"></a>
<img alt="Jalan di macOS, Windows, Android, iOS" src="https://img.shields.io/badge/jalan%20di-macOS%20%7C%20Windows%20%7C%20Android%20%7C%20iOS-24262D">
<a href="LICENSE.md"><img alt="Gratis dipakai" src="https://img.shields.io/badge/lisensi-gratis%20dipakai-24262D"></a>
</p>

<p align="center"><b>Bahasa Indonesia</b> · <a href="README.en.md">English</a></p>

<p align="center">
<a href="https://deckpad-silk.vercel.app/"><b>Coba di browser</b></a> · <a href="#download"><b>Download</b></a> · <a href="https://github.com/knxxy205/DeckPad"><b>Kasih star</b></a>
</p>

**HP lo nganggur? Jadiin remote buat komputer.** Agent coding minta izin? Jawab dari HP.

DeckPad mengubah HP jadi deck tombol, mouse, keyboard, webcam, dan layar kedua buat Mac dan Windows. HP dan komputer ngobrol langsung lewat Wi-Fi rumah atau kabel USB. Gratis, tanpa akun, iklan, atau pelacak.

**[Coba dulu di web](https://deckpad-silk.vercel.app/)**: pencet tombolnya langsung di browser, pakai data contoh, tanpa pasang apa-apa.

<p align="center"><img src="images/hero-id.png" alt="DeckPad di Mac, dengan halaman Deck dan Agent di HP"></p>

## Download

| Perangkat | File | Butuh |
|---|---|---|
| **Mac** | [DeckPad-0.4.0.dmg](../../releases/latest/download/DeckPad-0.4.0.dmg) | macOS 13 ke atas, Intel atau Apple silicon |
| **Windows** | [DeckPad-0.4.0-Setup.exe](../../releases/latest/download/DeckPad-0.4.0-Setup.exe) | Windows 10 atau 11, 64-bit |
| **Android** | [DeckPad-0.4.0-arm64-v8a.apk](../../releases/latest/download/DeckPad-0.4.0-arm64-v8a.apk) | Android 7.0 ke atas. HP lama 32-bit: [armeabi-v7a](../../releases/latest/download/DeckPad-0.4.0-armeabi-v7a.apk) |
| **iPhone** | [DeckPad-0.4.0-iPhone.ipa](../../releases/latest/download/DeckPad-0.4.0-iPhone.ipa) | iOS 15 ke atas, dipasang lewat [Sideloadly](https://sideloadly.io) |

Pasang di komputer **dan** di HP. Kalau mau mencocokkan file, pakai [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt).

## Mulai dalam tiga langkah

1. Buka DeckPad di komputer dan HP. Sambungkan keduanya ke Wi-Fi rumah yang sama.
2. Di komputer, klik **Pasangkan**. Kode QR muncul.
3. Di HP, ketuk **Pindai kode QR**. Selesai, berikutnya nyambung sendiri.

Nggak ada Wi-Fi? Colok kabel USB, panduannya muncul di aplikasi.

## Yang bisa dilakukan

### Deck

![Mengatur deck di komputer](images/desktop-deck-id.png)

- Tombol buat shortcut, buka aplikasi atau website, efek suara, dan OBS. Susun dengan diseret, atur warna dan ikonnya.
- **Smart Deck** ganti tombol sesuai aplikasi yang lagi dibuka: Premiere Pro, After Effects, DaVinci Resolve, CapCut, Photoshop, Figma, VS Code, browser, Word, Excel, dan lainnya.

### Mouse, musik, dan komputer

| | |
|---|---|
| ![Mouse](images/phone-mouse-id.png) | ![Musik](images/phone-music-id.png) |
| **Mouse dan keyboard.** Satu jari gerak, dua jari scroll, tiga jari drag. | **Musik.** Lagu, lirik, kontrol, dan volume tiap aplikasi. |
| ![Komputer](images/phone-computer-id.png) | ![Jam](images/phone-clock-id.png) |
| **Komputer.** Prosesor, memori, suhu, baterai, jaringan, kecerahan, mic, dan tangkapan layar. | **Jam.** Satu layar penuh, ditemani Dex. |

### Agent coding

![Halaman Agent](images/desktop-agents-id.png)

- Lihat agent mana yang lagi kerja, sudah berapa lama, dan sisa limitnya. Dex ngabarin kalau ada yang selesai, gagal, atau nanya.
- Kenal Claude Code, Claude Desktop, Codex, Antigravity, Gemini CLI, GitHub Copilot, OpenCode, Qwen Code, Kilo Code, Kimi Code, Cline, Goose, dan beberapa lagi. Sisa limit cuma tampil kalau agent-nya menyediakan.
- **Izinkan atau tolak dari HP** buat Claude Code, Codex, OpenCode, Kilo Code, dan Qwen Code.

Pemantauannya mati sampai lo nyalain sendiri.

### Layar kedua · Beta

![Mengatur posisi layar](images/desktop-screen-id.png)

- **Perluas** menambah ruang kerja di HP atau di komputer lain. **Cerminkan** menampilkan layar komputer apa adanya: cubit buat zoom, dan keyboard keluar sendiri pas lo ngetuk kolom ketik.
- Sampai dua layar sekaligus.

> [!IMPORTANT]
> Fitur ini masih beta. Kelancarannya tergantung Wi-Fi dan kartu grafis, dan 60 fps itu target, bukan jaminan. Jangan jadikan satu-satunya layar buat kerjaan penting. Hasil paling stabil: kabel USB buat HP, kabel LAN buat komputer.

### Webcam dan kirim file

- **Webcam:** kamera HP sampai 1080p di Zoom, Discord, OBS, atau browser.
- **Kirim file:** seret file ke DeckPad, sampai 4 GB per file, langsung tanpa internet. Penerima ditanya dulu, kecuali di komputer itu **Simpan file tanpa nanya dulu** dinyalakan (mati dari awal).

Aplikasinya tersedia dalam bahasa Indonesia dan Inggris, dan satu komputer bisa menyimpan sampai lima perangkat.

## Cara pasang

<details>
<summary><b>Mac</b></summary>

1. Buka file `.dmg`, seret DeckPad ke **Applications**, lalu buka.
2. DeckPad belum dinotarisasi Apple, jadi macOS menahannya sekali. Buka **System Settings → Privacy & Security**, lalu klik **Open Anyway**.
3. Ikuti setup di aplikasi. **Accessibility** dipakai supaya HP bisa menggerakkan mouse dan mengetik. **Screen Recording** cuma perlu buat Layar kedua.

**HP jadi webcam di Mac** lewat kamera virtual OBS: pasang [OBS](https://obsproject.com/download), klik **Start Virtual Camera** sekali, tutup OBS, lalu pilih **OBS Virtual Camera** di Zoom.
</details>

<details>
<summary><b>Windows</b></summary>

1. Jalankan `Setup.exe`. Installer-nya belum punya sertifikat penerbit, jadi SmartScreen bisa muncul. Cocokkan dulu SHA-256 filenya, baru pilih **More info → Run anyway**. Kalau antivirus menyebut nama ancaman, berhenti dan [lapor ke sini](../../issues).
2. Kalau firewall nanya, izinkan buat **Private networks**.
3. Buat webcam, pilih **DeckPad Camera** di Zoom, Discord, OBS, atau browser.
</details>

<details>
<summary><b>Android</b></summary>

1. Buka file `.apk` di HP, lalu izinkan pemasangan dari aplikasi yang lo pakai buat membukanya.
2. Ragu pilih yang mana? Ambil `arm64-v8a`.
</details>

<details>
<summary><b>iPhone</b></summary>

1. Pasang [Sideloadly](https://sideloadly.io) di komputer dan sambungkan iPhone.
2. Masukkan file `.ipa` dan pasang pakai Apple ID lo sendiri.
3. Di iPhone, buka **Settings → General → VPN & Device Management** dan percayai Apple ID itu.

Dengan Apple ID gratis, Apple membatasi masa pakainya 7 hari. Setelah itu pasang ulang dengan cara yang sama.
</details>

## Pembaruan

DeckPad mengecek versi baru di halaman ini. Mac, Windows, dan Android bisa memperbarui dari dalam aplikasi. iPhone cuma dikasih tahu, lalu pasang lagi lewat Sideloadly. Pasangan dan pengaturan lo tetap ada.

## Keamanan dan privasi

- Koneksi jaringan pakai TLS 1.3, dan tiap perangkat harus dipasangkan dulu lewat QR atau PIN.
- Perangkat bisa dihapus kapan aja dari HP maupun komputer, dan aksesnya langsung dicabut.
- Isi chat agent, nama project, token, dan kunci nggak disimpan dan nggak dikirim ke HP. Pengecualiannya cuma satu: kalau lo nyalain izinkan atau tolak dari HP, isi permintaan izinnya tampil di HP lo.
- Pakai di jaringan yang lo percaya, bukan Wi-Fi umum. Jangan buka port-nya ke internet.

Rinciannya, termasuk apa aja yang keluar ke internet, ada di [PRIVACY.md](PRIVACY.md). Nemu celah keamanan? Baca [SECURITY.md](SECURITY.md).

## Tanya jawab

**Gratis?** Ya, buat pribadi maupun kerja.

**Kode sumbernya ada?** Belum dibuka. Repo ini isinya installer, dokumentasi, dan tempat lapor masalah.

**HP nggak nemu komputernya.** Pastikan Wi-Fi-nya sama, bukan jaringan tamu, dan VPN mati. Masih nggak ketemu? Pakai kabel USB atau masukkan alamat IP yang ada di komputer.

**Limit agent kok kosong?** Nggak semua agent menyediakannya. Limit muncul setelah agent itu login dan pernah dipakai.

**Ada masalah.** Buka **Pengaturan → Tentang → Laporan beta** di komputer, salin isinya, lalu [buat laporan](../../issues/new/choose). Jangan sertakan PIN, kode QR, atau tangkapan layar pribadi.

## Suka DeckPad?

Kasih star di repo ini biar lebih banyak orang yang nemu. Punya ide atau nemu bug? [Tulis di sini](../../issues/new/choose).

DeckPad gratis, tanpa akun, dan tanpa iklan. Kalau DeckPad ngebantu kerjaan atau presentasi lo, lo bisa dukung pengembangannya seikhlasnya lewat [Saweria](https://saweria.co/Deckpad). Dukungan lo dipakai buat biaya tanda tangan installer dan waktu buat fitur baru.

## Lisensi

DeckPad gratis dipasang dan dipakai, buat pribadi maupun kerja, tapi **bukan open source**. Bagikan lewat link ke halaman ini, jangan unggah ulang atau jual installernya. Teks lengkapnya di [LICENSE.md](LICENSE.md), dan lisensi komponen pihak lain di [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Ikon tombol dari [Icons8](https://icons8.com). Logo agent dari [LobeHub](https://github.com/lobehub/lobe-icons). Nama dan logo produk lain milik pemiliknya masing-masing, dan DeckPad nggak berafiliasi dengan mereka.
