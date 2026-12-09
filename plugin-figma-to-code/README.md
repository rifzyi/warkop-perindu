# Kode Plugin Figma to Code — Warkop Perindu

Folder ini disiapkan untuk menampung kode HTML hasil plugin **Figma to Code** (Bernardo Ferrari, gratis & open-source), terpisah dari kode manual yang sudah ada di folder induk `warkop-html/`. Kode manual di induk **tidak diubah** — jadi keduanya bisa dibandingkan.

## Kenapa folder ini ada

Tadi di Figma, pluginnya sudah berhasil membuat kode untuk kesembilan layar, tapi tombol **Copy to clipboard**-nya mentok: browser Muse hanya bisa melihat 100 karakter pertama dan tidak bisa menempelkan clipboard itu ke mana pun.

Ternyata ada jalan lain yang tidak perlu clipboard sama sekali — **Download starter project**. Di README resmi pluginnya tertulis:

- Output bisa di-“download as a starter project” (bukan cuma copy)
- Untuk Web pilihannya: Vite, Next.js, atau **static HTML**
- Antarmukanya juga menyebut “code copying, and project downloads”

Jadi per layar, yang diunduh adalah file ZIP berisi proyek HTML statis, bukan teks yang harus di-copy. Browser Muse bisa menerima file unduhan itu, lalu isinya disimpan ke folder ini.

Sumber: https://raw.githubusercontent.com/bernaferrari/FigmaToCode/main/README.md

## Cara mengambilnya (per layar, ±1 menit)

1. Di Figma, pilih satu frame layar, jalankan plugin **Figma to Code**.
2. Pilih target **HTML** (bukan Tailwind/React dulu, supaya paling dekat dengan kode manual).
3. Klik **Download** / **Download starter project** → pilih **Static HTML**.
4. Simpan hasil unduhannya ke folder ini, satu subfolder per layar (lihat pemetaan di bawah).

## Pemetaan 9 layar

| Layar di Figma | File manual (sudah ada, jangan ditimpa) | Folder plugin |
|---|---|---|
| Masuk | `../login.html` | `masuk/` |
| Beranda | `../beranda.html` | `beranda/` |
| Kasir | `../kasir.html` | `kasir/` |
| Pembayaran | `../pembayaran.html` | `pembayaran/` |
| Shift | `../shift.html` | `shift/` |
| Stok & Menu | `../stok-menu.html` | `stok-menu/` |
| Riwayat | `../riwayat.html` | `riwayat/` |
| Laporan | `../laporan.html` | `laporan/` |
| Pengaturan | `../pengaturan.html` | `pengaturan/` |

## Status penerimaan kode — SELESAI 8 Des 2026

Semua 9 section DITERIMA lewat copy manual oleh Ahmad (browser Muse tidak bisa mengekstraknya langsung) dan tersimpan verbatim sebagai fragmen HTML, masing-masing lolos cek keseimbangan tag `<div>`:

| File | Ukuran | Tag div (buka = tutup) | Isi ringkas |
|---|---|---|---|
| `masuk/masuk.html` | 11.205 byte | 58 = 58 | Login Default, Login Error, dialog "Lupa password?" |
| `beranda/beranda.html` | 38.166 byte | 219 = 219 | Dashboard "Shift aktif" + "Shift ditutup" |
| `kasir/kasir.html` | 41.516 byte | 255 = 255 | Belum buka shift, keranjang kosong, keranjang terisi, sheet "Detail item", dialog "Hapus item?" |
| `pembayaran/pembayaran.html` | 47.643 byte | 279 = 279 | Tunai default, Tunai kurang bayar, QRIS, menunggu verifikasi, QRIS gagal, 2× Berhasil, dialog "Batalkan pesanan?" |
| `shift/shift.html` | 45.459 byte | 264 = 264 | Buka Shift siang/malam + 2 dialog konfirmasi, Tutup Shift, sheet konfirmasi tutup, "Shift berhasil ditutup" |
| `stok-menu/stok-menu.html` | 73.621 byte | 401 = 401 | 3 varian daftar stok, form Tambah/Edit Menu (terisi + kosong), dialog "Tandai Sosis habis?", dialog "Menu berhasil disimpan" |
| `riwayat/riwayat.html` | 107.597 byte | 630 = 630 | **Gabungan Riwayat + Laporan** dalam satu wrapper (2086×2018): Riwayat Transaksi, Detail Transaksi, OMZET PER SHIFT, MENU TERLARIS, RIWAYAT SELISIH KAS |
| `pengaturan/pengaturan.html` | 53.305 byte | 300 = 300 | Pengaturan Akun + Manajemen Pengguna, Tambah/Edit Pengguna (Shope/Jalil/Karno) + dialog suksesnya, "Keluar dari akun?" |

Catatan: Laporan tidak punya file sendiri karena frame-framenya ikut ter-copy dalam blok yang sama dengan Riwayat (satu wrapper dari plugin) — isinya lengkap di `riwayat/riwayat.html`.

## Yang perlu diingat soal kualitasnya

Kode plugin ini sifatnya **starter code**: kebanyakan `<div>`, gambar/vektor kadang jadi placeholder, dan belum ada logika aplikasi (tanpa state, navigasi, atau backend). Itu normal — pluginnya sendiri bilang hasilnya “starting points, not generated production applications”.

Jadi ekspektasi yang jujur: kode plugin bagus sebagai **pembanding** untuk BAB VI laporan, bukan pengganti kode manual yang sudah rapi di folder induk.
