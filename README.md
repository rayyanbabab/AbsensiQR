# 📷 Absensi QR (CodeIgniter 4 Edition)

Sistem informasi presensi **Siswa** dan **Guru** berbasis pemindaian **QR Code** yang dibangun menggunakan **CodeIgniter 4**. Mendukung proses absen masuk/pulang, pembuatan kartu QR otomatis, impor/ekspor data CSV, dan pelaporan kehadiran.

> [!NOTE]
> Versi migrasi modern berbasis **Next.js + Prisma** tersedia pada repository [`absensi-next-app`](https://github.com/rayyanbabab/absensi-next-app) dan [`Absensi-QR-NextJS`](https://github.com/rayyanbabab/Absensi-QR-NextJS).

---

## 🚀 Fitur Utama

- **Stasiun Scan QR (`/scan`, `/scan/masuk`, `/scan/pulang`)**: Pemindaian QR Code real-time untuk mencatat kehadiran masuk dan pulang siswa/guru.
- **Manajemen Data Sekolah**: CRUD data **Siswa** (termasuk impor/ekspor CSV dan aksi massal), **Guru**, **Kelas**, dan **Jurusan**.
- **Generator & Unduh QR Code (`/admin/generate`)**: Pembuatan dan pengunduhan QR Code secara individu maupun massal untuk siswa dan guru.
- **Rekap & Koreksi Kehadiran**: Pemantauan presensi siswa berdasarkan kelas/tanggal serta presensi guru, lengkap dengan fitur edit status kehadiran.
- **Generate Laporan (`/admin/laporan`)**: Pembuatan laporan presensi siswa dan guru.
- **Manajemen Petugas & Pengaturan**: Pengelolaan akun petugas berbasis **Myth/Auth** dan pengaturan umum sekolah.

---

## 🛠️ Tech Stack

- **Framework**: PHP, CodeIgniter 4 (`codeigniter4/framework`)
- **Autentikasi**: Myth/Auth (`myth/auth`)
- **QR Generator**: `endroid/qr-code`
- **Testing**: PHPUnit, `mikey179/vfsstream`, Faker

---

## ⚙️ Instalasi & Menjalankan Secara Lokal

1. **Clone repository**
   ```bash
   git clone https://github.com/rayyanbabab/AbsensiQR.git
   cd AbsensiQR
   ```

2. **Install dependensi PHP**
   ```bash
   composer install
   ```

3. **Konfigurasi environment & database**
   ```bash
   cp .env.example .env
   ```
   Atur konfigurasi database MySQL pada `.env`, lalu jalankan migrasi/seeder:
   ```bash
   php spark migrate
   php spark db:seed
   ```

4. **Jalankan server lokal**
   ```bash
   php spark serve
   ```
