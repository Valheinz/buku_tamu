# Buku Tamu Kampus

## Identitas
- Nama: Esa Cahya Krishna Putra
- NIM: A12.2025.07335
- Mata kuliah: Pemrograman Web Dasar
- Tema: Buku Tamu
- Pertemuan: 10 (Menjalankan PHP dan penerima)

## Tujuan dan batas
Menyiapkan form buku tamu (nama, email, pesan), membuktikan bahwa PHP dijalankan
oleh server Apache, dan menyediakan halaman penerima `proses.php`.
Pada tahap ini data form belum dibaca, belum disimpan, dan belum ada pengiriman email.

## Cara menjalankan
- Kebutuhan: XAMPP, Apache, PHP 8.x
- Folder: `C:\xampp\htdocs\minggu10`
- Start Apache melalui XAMPP Control Panel (MySQL tidak diperlukan)
- URL: http://localhost/minggu10/index.php

## Daftar berkas
| Berkas | Fungsi |
|---|---|
| index.php | Form dengan tiga kolom: nama, email, pesan |
| style.css | Tampilan form |
| latihan.php | Percobaan variabel, echo, dan if |
| proses.php | Halaman tujuan form (sementara, belum membaca data) |
| cek-lingkungan.php | Alat bantu untuk memeriksa versi PHP dan mbstring |

## Hasil uji aktual
Isi dengan hasil yang benar-benar Anda amati.

| ID uji | Perubahan / tindakan | Prediksi | Hasil aktual | Status (L/G) |
|---|---|---|---|---|
| W10-01 | jumlah = 1, status = "aktif" | Jumlah pesan: 1; Form siap | | |
| W10-02 | jumlah diubah menjadi 3 | Jumlah pesan: 3; Form siap | | |
| W10-03 | jumlah = 3, status = "tutup" | Jumlah pesan: 3; Form ditutup | | |
| Form | Isi form lalu klik Kirim | Pindah ke proses.php, tampil "Halaman penerima sudah terbuka" | | |
| Env | Buka cek-lingkungan.php | Versi PHP dan mbstring: tersedia | | |

## Kendala dan perbaikan
- Gejala:
- Dugaan penyebab:
- Perbaikan:
- Hasil uji ulang:

## Catatan
Setelah pengujian, nilai di latihan.php dikembalikan ke jumlah = 1 dan status = "aktif".
