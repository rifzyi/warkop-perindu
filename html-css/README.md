# Versi HTML + CSS Terpisah

Versi ini isinya SAMA dengan folder plugin-figma-to-code (kode hasil plugin
Figma to Code dari desain Warkop Perindu), hanya strukturnya dirapikan:

- Seluruh styling yang semula tertulis inline pada setiap elemen
  (atribut style="...") diekstrak menjadi file CSS terpisah per layar.
- Setiap file HTML terhubung ke file CSS-nya lewat <link rel="stylesheet">.
- Isi gaya (warna, ukuran, posisi) tidak berubah sama sekali.

## Isi (pasangan HTML + CSS per layar)
- masuk.html + masuk.css — Layar Masuk
- beranda.html + beranda.css — Layar Beranda
- kasir.html + kasir.css — Layar Kasir
- pembayaran.html + pembayaran.css — Layar Pembayaran
- shift.html + shift.css — Layar Shift
- stok-menu.html + stok-menu.css — Layar Stok & Menu
- riwayat.html + riwayat.css — Layar Riwayat & Laporan
- pengaturan.html + pengaturan.css — Layar Pengaturan
