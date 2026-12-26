# Privasi DeckPad

Singkatnya: DeckPad nggak punya akun, nggak punya server sendiri, nggak ada iklan, dan nggak ada pelacak. HP dan komputer lo ngobrol langsung lewat Wi-Fi rumah, kabel LAN, atau USB.

## Yang tetap di perangkat lo

- Gambar layar, kamera HP, sentuhan, ketikan, clipboard, dan file yang lo kirim jalan langsung antarperangkat yang sudah dipasangkan. Di jaringan, semuanya memakai TLS 1.3. Lewat kabel USB, datanya jalan di kabel itu.
- Kunci pasangan disimpan di Keychain (Mac, iPhone), Credential Manager (Windows), atau penyimpanan aman Android. Hapus perangkat di **Home** untuk mencabut aksesnya.
- Clipboard mati dari awal. Kalau lo nyalakan, HP yang sudah dipasangkan bisa membaca teks yang disalin. Isi yang ditandai rahasia oleh password manager dilewati.
- File nunggu persetujuan penerima. Di komputer ada pilihan **Simpan file tanpa nanya dulu** (mati dari awal): kalau dinyalakan, file dari perangkat yang sudah dipasangkan langsung disimpan. Lokasinya di Downloads pada komputer, Downloads/DeckPad pada Android 10 ke atas, folder unduhan aplikasi pada Android lama, atau Files → On My iPhone → DeckPad pada iPhone. Daftar file dan pratinjaunya tetap di perangkat penerima. File hanya dibuka atas permintaan lo.

## Yang keluar ke internet

| Kapan | Ke mana | Apa yang dikirim |
|---|---|---|
| Lagu lagi diputar dan butuh lirik | lrclib.net | Judul, artis, album, dan durasi lagu |
| Lagu lagi diputar dan sampulnya nggak ada | itunes.apple.com | Judul dan artis |
| Mengecek versi baru (bisa dimatikan) | github.com | Permintaan biasa ke halaman rilis DeckPad |
| Limit agent dilihat dan pemantauan nyala | Program resmi agent itu di komputer lo | Ditentukan oleh program itu, bukan DeckPad |

Seperti semua situs, layanan di atas bisa melihat alamat IP lo. Aturan mereka sendiri yang berlaku.

## Agent coding

Mati dari awal. Kalau nyala, DeckPad membaca catatan lokal agent untuk tahu nama, status, lama jalan, dan angka pemakaiannya. Isi chat, nama project, token, dan kunci nggak disimpan dan nggak dikirim ke HP.

**Izinkan atau tolak dari HP** itu tombol terpisah per agent dan juga mati dari awal. Kalau lo nyalain di komputer, DeckPad nambahin satu baris atau satu file kecil ke pengaturan agent itu (dicabut lagi pas dimatiin). Bisa buat Claude Code, Codex, OpenCode, Kilo Code, dan Qwen Code. Tiap agent-nya minta izin, perintah atau isi perubahan filenya dan nama foldernya dikirim langsung ke HP lo yang tersambung lewat jalur terenkripsi, buat ditampilin doang. Nggak disimpan, nggak dicatat, nggak lewat internet.

**Limit Antigravity CLI** juga tombol sendiri dan mati dari awal. Kalau lo nyalain, DeckPad nambahin dirinya ke baris status Antigravity (dicabut lagi pas dimatiin). Antigravity ngasih datanya ke DeckPad di komputer yang sama, dan yang disimpan cuma persen sisa sama waktu reset.

**Volume tiap aplikasi di Mac** butuh izin yang macOS sebut perekaman audio sistem. Suara aplikasi yang lo pelanin lewat DeckPad sebentar, terus langsung diputar lagi lebih pelan di Mac yang sama. Nggak direkam, nggak disimpan, nggak dikirim ke mana pun. Aplikasi yang volumenya 100% nggak disentuh.

## Izin

- **Kamera**: scan QR dan jadi webcam.
- **Accessibility (Mac)**: supaya HP bisa gerakin mouse dan ngetik.
- **Screen Recording (Mac)**: supaya layarnya bisa tampil di HP.
- **Automation (Mac)**: buat tahu lagu yang lagi diputar Spotify atau Music. DeckPad memeriksa Music dan Spotify secara terpisah. Saat lo menekan tombol untuk memeriksa akses, DeckPad bisa membuka salah satunya sebentar. Pemeriksaan latar belakang tidak meminta atau mereset izin.
- **Jaringan lokal dan notifikasi**: buat nemuin komputer dan ngasih kabar.

Pas layar komputer ditampilkan di HP (**Mirror**) dan lo ngetuk sesuatu, DeckPad ngecek apakah yang lo ketuk itu kolom ketik, biar keyboard HP bisa keluar sendiri. Yang dikirim ke HP cuma iya atau nggak dan letak kolomnya, bukan isinya.

Di Mac Apple silicon, selama layar tambahan nyala, DeckPad mengubah setelan **When connected to TV** jadi **Use as Extended Display** biar macOS nggak nanya di tengah jalan. Begitu layarnya mati, setelannya balik kayak semula.

## Laporan masalah

Saat memakai Screen, komputer menyimpan catatan lokal terbatas tentang waktu mulai, nomor percobaan, ukuran layar, konfigurasi video, waktu pemrosesan, dan kegagalan. HP mencatat tahapan yang sama di log aplikasi. Catatan ini tidak berisi gambar, input, PIN, atau token.

DeckPad nggak ngirim laporan sendiri. **Settings → About → Beta report** cuma menyalin teks, dan lo yang nentuin mau dikirim atau nggak.

---

**In short (English):** DeckPad has no account, no server of its own, no ads and no tracking. Your devices talk to each other directly. Only four things reach the internet: song title and artist (lrclib.net for lyrics, itunes.apple.com for covers), the update check (github.com, can be turned off), and whatever your own coding agent's program does when you look at its limits.
