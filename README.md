# PPDB Online SMK Nusantara v3 (PHP + MySQL)

Tugas Pemrograman Web Pertemuan 12: pengembangan aplikasi PPDB Online SMK Nusantara dengan fitur pas foto dan unduh bukti pendaftaran.
Dibuat dengan PHP native, MySQL, dan Bootstrap 5.

## Yang Baru di Versi 3 (Pertemuan 12)
- **Pas foto di biodata**: upload pas foto 3x4 (JPG/PNG, maks. 2 MB) dengan pratinjau dan cek ukuran langsung di browser, wajib diisi
- **lihat-foto.php**: menampilkan pas foto dengan cek hak akses (siswa hanya fotonya sendiri, admin semua)
- **Bukti pendaftaran** (`siswa/bukti.php`): nomor pendaftaran, pas foto, biodata, jurusan, status, dan daftar berkas, dengan tombol **Unduh PDF** dan **Cetak**
- Menu **Bukti** di navbar siswa, pas foto tampil di dashboard siswa dan detail admin
- Admin tidak bisa memverifikasi pendaftar yang belum mengupload pas foto
- Nama berkas otomatis sesuai jenisnya (contoh: `Kartu Keluarga.pdf`)
- Database: `ALTER TABLE pendaftaran ADD COLUMN foto VARCHAR(255) NULL AFTER no_hp`

## Fitur dari Versi 2 (Pertemuan 11)
- **Upload berkas persyaratan**: Kartu Keluarga, Akta Kelahiran, dan Rapor (JPG/PNG/PDF, maks. 2 MB)
- **Akses berkas aman**: file disimpan dengan nama acak, folder `uploads/` diblokir, dan file hanya bisa dibuka lewat `lihat-berkas.php` oleh pemiliknya atau admin
- **Riwayat status**: setiap perubahan status verifikasi tercatat (waktu, status lama → baru, catatan, oleh siapa)
- **Laporan admin**: statistik pendaftar, rekap per jurusan (sisa kuota, rata-rata nilai), tabel data dengan filter
- **Export CSV (Excel)** sesuai filter laporan
- **Beranda lebih lengkap**: persyaratan pendaftaran dan jadwal pelaksanaan
- Verifikasi hanya bisa dilakukan jika berkas sudah lengkap

## Fitur Lengkap

**Calon Siswa**
- Registrasi akun dan login
- Mengisi biodata + pas foto, data orang tua, nilai rata-rata, dan memilih jurusan
- Upload berkas persyaratan
- Dashboard 5 tahapan (registrasi → biodata → berkas → verifikasi → pengumuman) + riwayat status
- Memperbaiki biodata/berkas jika ditolak panitia
- Unduh / cetak bukti pendaftaran dengan pas foto

**Admin / Panitia**
- Dashboard rekap pendaftar
- Data pendaftar dengan filter, pencarian, dan kelengkapan berkas
- Detail pendaftar: lihat berkas, verifikasi (terverifikasi / ditolak + catatan), riwayat status
- Seleksi otomatis: ranking nilai per jurusan sesuai kuota
- Buka / tutup pengumuman hasil seleksi
- Kelola jurusan (tambah, edit, hapus, atur kuota)
- Laporan PPDB + unduh CSV

**Umum**
- Beranda: alur pendaftaran, persyaratan, jadwal, dan daftar jurusan
- Pengumuman: cek hasil seleksi dengan nomor pendaftaran

## Struktur Folder
```
ppdb-smk-nusantara-v3/
├── config.php              # koneksi database, session, fungsi bantu (cek login, riwayat, dll)
├── includes/               # header (navbar) dan footer
├── assets/style.css
├── index.php               # beranda
├── register.php / login.php / logout.php
├── pengumuman.php          # cek hasil seleksi
├── lihat-berkas.php        # menampilkan berkas dengan cek hak akses
├── lihat-foto.php          # menampilkan pas foto dengan cek hak akses
├── uploads/                # berkas siswa (diblokir lewat .htaccess)
│   └── foto/               # pas foto siswa
├── siswa/                  # dashboard, biodata + pas foto, berkas, bukti pendaftaran
├── admin/                  # dashboard, pendaftar, detail, seleksi, jurusan, laporan, export-csv
├── README.md
└── database.sql            # struktur dan data awal database
```

## Tabel Database (`ppdb_smk_nusantara_v3`)
| Tabel | Isi |
|---|---|
| `users` | akun login (role `siswa` / `admin`), password di-hash |
| `jurusan` | kode, nama, kuota, deskripsi |
| `pendaftaran` | biodata, **pas foto**, nilai, jurusan pilihan, status verifikasi, status seleksi |
| `berkas` | berkas yang diupload (jenis, nama file, ukuran, waktu upload) |
| `riwayat_status` | riwayat perubahan status verifikasi |
| `pengaturan` | status pengumuman dibuka / ditutup |

## Cara Menjalankan (XAMPP)
1. Copy folder `ppdb-smk-nusantara-v3` ke `C:\xampp\htdocs\`
2. Start **Apache** dan **MySQL** di XAMPP Control Panel
3. Buka `http://localhost/phpmyadmin` → tab **Import** → pilih `database.sql` → **Import**
4. Buka `http://localhost/ppdb-smk-nusantara-v3`

## Akun Demo
| Role | Email | Password |
|---|---|---|
| Admin | admin@smknusantara.sch.id | admin123 |
| Calon siswa | rizky@gmail.com | siswa123 |

Akun calon siswa lain: nabila@gmail.com, dimas@gmail.com, ayu@gmail.com (password: siswa123).
Akun Ayu sengaja belum mengupload Rapor untuk contoh berkas yang belum lengkap.
