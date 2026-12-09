# Warkop Perindu — Prototipe Antarmuka Aplikasi Kasir & Rekap Shift

Repositori ini berisi prototipe antarmuka (front-end) aplikasi **Warkop Perindu**, yaitu aplikasi kasir dan rekap shift untuk usaha warung kopi. Setiap layar ditempatkan pada foldernya masing-masing dan dapat dibuka serta diklik berpindah antar layar, meniru alur prototipe pada desain Figma.

Desain antarmuka dibuat dengan Figma, kemudian diekspor menjadi HTML & CSS menggunakan plugin Figma to Code. Proyek ini merupakan bagian dari Final Project mata kuliah Interaksi Antarmuka dan Pengalaman Pengguna, Program Studi Sistem Informasi, Institut Teknologi dan Bisnis Tuban.

## Fitur Utama

- **Masuk** (`masuk/`) — Halaman masuk akun dengan pilihan peran (pemilik/pegawai), termasuk state error "username atau password salah" (`masuk/error.html`).
- **Beranda** (`beranda/`) — Dashboard berisi status shift aktif, kas awal, jumlah pesanan hari ini, peringatan menu menipis/habis, catatan serah terima, menu navigasi, dan transaksi terakhir. Tersedia juga state saat shift ditutup (`beranda/shift-ditutup.html`).
- **Kasir** (`kasir/`) — Pembuatan pesanan dari daftar menu minuman dan makanan, daftar pesanan berjalan, serta tombol menuju pembayaran. Tersedia state pesanan kosong (`kasir/kosong.html`) dan state sebelum shift dibuka (`kasir/belum-buka-shift.html`).
- **Pembayaran** (`pembayaran/`) — Pembayaran tunai dengan perhitungan kembalian dan nominal cepat, termasuk state uang kurang (`pembayaran/kurang-bayar.html`), pembayaran QRIS (`pembayaran/qris.html`, `pembayaran/qris-menunggu.html`, `pembayaran/qris-gagal.html`), dan halaman berhasil (`pembayaran/berhasil.html`, `pembayaran/berhasil-qris.html`).
- **Shift** (`shift/`) — Buka shift dengan pilihan shift siang/malam, kas awal, dan catatan serah terima; tutup shift dengan perhitungan selisih kas (`shift/tutup.html`) beserta ringkasannya (`shift/berhasil.html`).
- **Stok & Menu** (`stok-menu/`) — Daftar menu beserta harga, kategori, dan status stok (tersedia/menipis/habis), dilengkapi pencarian serta form tambah dan edit menu (`stok-menu/tambah.html`, `stok-menu/edit.html`).
- **Riwayat** (`riwayat/`) — Daftar transaksi dengan filter tanggal dan total transaksi, serta halaman detail per transaksi (`riwayat/detail.html`).
- **Laporan** (`laporan/`) — Rekap omzet per shift, daftar menu terlaris, dan riwayat selisih kas.
- **Pengaturan** (`pengaturan/`) — Pengaturan akun, manajemen pengguna khusus pemilik (tambah dan edit pengguna: `pengaturan/tambah-pengguna.html`, `pengaturan/edit-pengguna.html`), dan tombol keluar.

## Teknologi

- HTML5
- CSS inline (hasil ekspor plugin Figma to Code)
- Desain: Figma (bingkai 390 × 844 px, font Roboto, palet krem `#FFFCF5` dan cokelat `#5C3B25`)

## Struktur Repository

```
warkop-perindu/
├── index.html            # Mengalihkan ke layar Masuk
├── README.md
├── masuk/                # index.html + error.html
├── beranda/              # index.html + shift-ditutup.html
├── kasir/                # index.html + kosong.html + belum-buka-shift.html
├── pembayaran/           # index.html + state-state pembayaran
├── shift/                # index.html + tutup.html + berhasil.html
├── stok-menu/            # index.html + tambah.html + edit.html
├── riwayat/              # index.html + detail.html
├── laporan/              # index.html
└── pengaturan/           # index.html + tambah-pengguna.html + edit-pengguna.html
```

Di setiap halaman terdapat bar navigasi demo di bagian bawah untuk berpindah antar layar.

## Cara Akses

Prototipe ini dapat diakses secara online melalui GitHub Pages:

**https://rifzyi.github.io/warkop-perindu/**

Halaman akan langsung mengarah ke layar Masuk; gunakan bar navigasi di bagian bawah untuk berpindah ke layar lainnya. Prototipe juga dapat dijalankan secara lokal dengan membuka berkas `index.html` pada peramban.

## Batasan Prototipe

Prototipe ini hanya mencakup tampilan antarmuka (front-end) dan **belum terhubung ke backend maupun database**. Seluruh data yang tampil (menu, transaksi, kas, dan pengguna) bersifat contoh/statis: tombol dan formulir belum memproses data sungguhan, gambar masih menggunakan placeholder, dan perpindahan antar layar dilakukan melalui bar navigasi demo di bagian bawah halaman.

## Tautan

- Desain Figma: https://www.figma.com/design/nNomT8akFqPv1MjN49lUPk/UI-UX-WARKOP-PERINDU
- Repository GitHub: https://github.com/rifzyi/warkop-perindu
