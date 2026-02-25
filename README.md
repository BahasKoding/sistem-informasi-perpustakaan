# Sistem Informasi Perpustakaan (perpustakaan-pkl)

<p align="center">
  <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="300">
</p>

## 📌 Deskripsi Project
Sistem Informasi Perpustakaan yang dikembangkan untuk manajemen operasional perpustakaan secara digital, mencakup sirkulasi buku, donasi, pendaftaran anggota, hingga pelaporan otomatis.

> [!IMPORTANT]
> **Arsip PKL 2022**
> Project ini dikembangkan saat PKL tahun 2022 bersama Daffa & Nur. Repo asli dikelola oleh Daffa. Versi ini merupakan arsip saja.

## 🛠️ Tech Stack
- **Framework**: Laravel 9.x (PHP 8.0+)
- **UI Template**: AdminLTE 3 (Bootstrap 4 & 5)
- **Database**: MySQL
- **Library Utama**:
  - `yajra/laravel-datatables`: Server-side processing untuk tabel.
  - `codedge/laravel-fpdf` & `dompdf`: Eksport laporan PDF.
  - `sweet-alert`: Notifikasi popup interaktif.
  - `Select2`: Dropdown pencarian dinamis.

## 🚀 Fitur Utama
1. **Manajemen Sirkulasi**: Peminjaman, Pengembalian, dan sistem Denda otomatis.
2. **Donasi Buku**: Alur pengajuan donasi dari user hingga masuk ke stok perpustakaan.
3. **Multi-Role Access**: Guest, Member, Staff, dan Admin dengan hak akses berbeda.
4. **Pelaporan Detail**: Laporan transaksi, stok, dan statistik buku terpopuler dalam format PDF.
5. **Sistem Notifikasi**: Pembaruan status transaksi secara real-time kepada user.

## 📂 Struktur Penting
- `app/Http/Controllers`: Logika bisnis utama.
- `resources/views/layout`: Template AdminLTE.
- `routes/web.php`: Definisi rute aplikasi.

---
© 2022 - PKL Team (Daffa, Nur, & Team)

