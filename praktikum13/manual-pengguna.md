# Manual Pengguna — SIMPUS-Mini

> **Catatan:** dokumen ini berisi langkah bertekstur lengkap sebagai pengganti tangkapan layar.
> Sisipkan screenshot nyata pada tiap langkah bertanda **[Screenshot]** saat didemokan.
>
> URL contoh di bawah memakai `http://localhost:8000/...` (PHP built-in server). Kalau menjalankan lewat Laragon, sesuaikan menjadi:
> - `http://jobsheet13.test/...` (virtual host langsung), atau
> - `http://dp2026.test/kode-praktikum/jobsheet-13/...` (bersarang di bawah domain proyek)
>
> Path selanjutnya di tiap langkah sama persis, tinggal ganti bagian domainnya saja.

## Daftar Isi

1. [Registrasi & Login Petugas](#1-registrasi--login-petugas)
2. [Mengelola Data Buku](#2-mengelola-data-buku)
3. [Mengelola Data Anggota](#3-mengelola-data-anggota)
4. [Meminjamkan Buku](#4-meminjamkan-buku)
5. [Mengembalikan Buku](#5-mengembalikan-buku)
6. [Melihat Riwayat Peminjaman](#6-melihat-riwayat-peminjaman)
7. [Logout](#7-logout)

---

## 1. Registrasi & Login Petugas

1. Buka `http://localhost:8000/auth/register.php`.
2. Isi **Nama**, **Username**, **Password** (minimal 6 karakter), klik **Daftar**.

   <img width="541" height="513" alt="image" src="https://github.com/user-attachments/assets/88319187-31dc-43de-a6e2-126f86f28282" />

3. Setelah berhasil, Anda akan diarahkan ke halaman Login. Masukkan username & password yang baru dibuat, klik **Masuk**.

   <img width="669" height="376" alt="image" src="https://github.com/user-attachments/assets/74101e24-931d-4e98-bdbe-a2e7ecb26f75" />

4. Setelah berhasil login, navbar menampilkan nama petugas dan tombol **Logout**, serta menu tambahan (**Tambah Buku**, **Daftar/Tambah Anggota**, **Peminjaman**) yang tidak terlihat oleh Tamu.
   
   <img width="1312" height="758" alt="image" src="https://github.com/user-attachments/assets/8cb065bc-fee6-40fa-bc95-d21761e783a1" />


## 2. Mengelola Data Buku

1. Klik menu **Tambah Buku**, isi **Judul**, **Pengarang**, **Tahun**, **ISBN**, **Stok**, **Kategori**, lalu klik **Simpan**.
   
   <img width="617" height="709" alt="image" src="https://github.com/user-attachments/assets/c1d5ca2f-2536-49cb-a23d-04aec9269cad" />

2. Buku baru langsung tampil di **Daftar Buku**. Gunakan kolom pencarian untuk menyaring berdasarkan judul.
   
   <img width="959" height="597" alt="image" src="https://github.com/user-attachments/assets/c8302b4d-2619-44d1-ae28-c2a62f230d57" />

3. Klik **Edit** pada baris buku untuk mengubah data, atau **Hapus** untuk menghapus (akan muncul konfirmasi sebelum data benar-benar dihapus).

## 3. Mengelola Data Anggota

Alurnya sama dengan Buku: menu **Tambah Anggota** → isi form → tampil di **Daftar Anggota** → **Edit**/**Hapus** tersedia per baris.

## 4. Meminjamkan Buku

1. Klik menu **Peminjaman Baru**.
2. Pilih **Anggota** dan **Buku** (hanya buku dengan stok tersedia yang muncul di pilihan), klik **Simpan Peminjaman**.

   <img width="1193" height="605" alt="image" src="https://github.com/user-attachments/assets/23513c7f-80a6-4b2a-a538-6b3b81be9c3d" />

3. Kembali ke Beranda — kartu "Sedang Dipinjam" bertambah, dan stok buku terkait di Daftar Buku berkurang 1.

## 5. Mengembalikan Buku

1. Klik menu **Pengembalian**.
2. Cari transaksi berdasarkan nama anggota atau judul buku (opsional), lalu klik **Kembalikan** pada baris yang sesuai.

   <img width="1186" height="425" alt="image" src="https://github.com/user-attachments/assets/ff5e8fe1-08b9-4bbb-a1df-108f5f368ebe" />

3. Stok buku terkait bertambah kembali 1, dan transaksi hilang dari daftar peminjaman aktif.

## 6. Melihat Riwayat Peminjaman

1. Klik menu **Riwayat**.
2. Pilih nama anggota dari dropdown, klik **Tampilkan**.
3. Tabel menampilkan seluruh riwayat peminjaman anggota tersebut beserta status (**Dipinjam**/**Selesai**).
   
   <img width="607" height="284" alt="image" src="https://github.com/user-attachments/assets/bbc82be2-b062-452c-b0f6-0150c8cc0685" />

   <img width="850" height="378" alt="image" src="https://github.com/user-attachments/assets/934a352b-e86b-44b4-b393-061f0af3b82c" />


## 7. Logout

Klik **Logout** di navbar kanan atas untuk mengakhiri sesi. Setelah logout, menu-menu yang membutuhkan login (Tambah Buku, Anggota, Peminjaman) akan hilang dari navbar dan halamannya tidak bisa diakses langsung (otomatis diarahkan ke halaman Login).
