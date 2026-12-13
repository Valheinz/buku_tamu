# Buku Tamu Kampus

## Identitas
- Nama: Esa Cahya Krishna Putra
- NIM: A12.2025.07335
- Mata kuliah: Pemrograman Web Dasar
- Tema: Buku Tamu
- PjBL 1, minggu 9-12

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) melalui form HTML, memprosesnya dengan PHP
melalui metode POST, memvalidasi di server, lalu menampilkan respons sukses atau daftar
kesalahan.

Batas aplikasi: data **tidak disimpan permanen** (tanpa database) dan **tidak ada
pengiriman email**.

## Cara menjalankan
- Kebutuhan: XAMPP, Apache, PHP 8.x, ekstensi mbstring aktif
- Folder: `C:\xampp\htdocs\pwebdasar\buku_tamu`
- Start Apache melalui XAMPP Control Panel (MySQL tidak diperlukan)
- URL: http://localhost/pwebdasar/buku_tamu/index.php

## Daftar berkas
| Berkas | Fungsi |
|---|---|
| index.php | Form dengan tiga kolom |
| style.css | Tampilan |
| proses.php | Menerima POST, validasi server, menampilkan respons |
| latihan.php | Percobaan variabel, echo, dan if (minggu 10) |
| cek-lingkungan.php | Alat bantu pemeriksa versi PHP dan mbstring |

## Aturan input
- Nama: wajib, maksimal 80 karakter setelah trim.
- Email: format valid, maksimal 120 karakter.
- Pesan: wajib, maksimal 500 karakter setelah trim.

## Hasil uji aktual
Status: L = lulus, G = gagal.

| ID uji | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W12-01 | Rani; rani@example.com; Halo kampus | Sukses; tiga nilai tampil; 200 | Halaman "Data berhasil diterima", nama, email, dan pesan tampil sesuai isian, status 200 | L |
| W12-02 | Nama hanya spasi; lainnya valid | Nama ditolak; 422 | Halaman "Periksa kembali isian", "Nama wajib diisi, maksimal 80 karakter.", status 422 | L |
| W12-03 | Email `rani@`; lainnya valid | Email ditolak; 422 | Halaman "Periksa kembali isian", "Email belum valid atau terlalu panjang.", status 422 | L |
| W12-04 | Pesan kosong/spasi; lainnya valid | Pesan ditolak; 422 | Halaman "Periksa kembali isian", "Pesan wajib diisi, maksimal 500 karakter.", status 422 | L |
| W12-05a | Nama 80 huruf A | Lolos panjang | Halaman "Data berhasil diterima", nama lolos panjang | L |
| W12-05b | Nama 81 huruf A | Ditolak; 422 | Halaman "Periksa kembali isian", "Nama wajib diisi, maksimal 80 karakter.", status 422 | L |
| W12-06a | Pesan 500 huruf A | Lolos panjang | Halaman "Data berhasil diterima", pesan lolos panjang | L |
| W12-06b | Pesan 501 huruf A | Ditolak; 422 | Halaman "Periksa kembali isian", "Pesan wajib diisi, maksimal 500 karakter.", status 422 | L |
| W12-07a | Email valid 120 karakter | Lolos panjang | Data berhasil diterima, email tampil utuh, status 200 | L |
| W12-07b | Email valid 121 karakter | Ditolak; 422 | Halaman "Periksa kembali isian", "Email belum valid atau terlalu panjang." | L |
| W12-08 | Pesan `<b>Halo</b>` | Tag tampil sebagai teks, tidak menjadi tebal | Halaman "Data berhasil diterima", pesan tampil sebagai teks | L |
| W12-09 | Buka proses.php langsung (GET) | Ditolak; 405 | Tampil "Gunakan form untuk mengirim data." | L |
| Gabungan | Nama spasi; email `rani@`; pesan `Halo` | Dua pesan kesalahan; 422 | Tampil dua pesan (nama dan email), pesan tidak error, status 422 | L |

## Kegagalan dan perbaikan
Tidak ada kegagalan pada saat pengujian.

## Catatan pengujian
Pengujian memakai atribut `novalidate` dan pelepasan `maxlength` sementara agar validasi
server dapat dibuktikan. Semua atribut sudah dipulihkan sebelum commit akhir.

## Luaran akhir
- Tautan repository: https://github.com/Valheinz/buku_tamu