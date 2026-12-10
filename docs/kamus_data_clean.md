# Kamus Data Bersih - OULAD

Dokumen ini mencatat definisi file `clean_*` hasil ETL T1–T5.
Dokumen ini memakai kalimat pendek. Satu kalimat memuat satu informasi.

Keterangan status:
- **Terverifikasi**: cocok dengan file bersih. Dicek lewat validasi pada 10 Des 2026.
- Hasil validasi: 42 pengecekan, 0 SALAH.

Lokasi file: `data_raw/data_clean/`.
Catatan nama: file hasil akhir bernama `clean_hasil.csv`. Dokumen rencana menulis `clean_hasil_akhir.csv`.

## 1. Daftar file

| File | Sumber | Baris | Kolom | Peran di DW |
|---|---|---|---|---|
| `clean_siswa_periode.csv` | studentInfo + studentRegistration + studentVle + studentAssessment | 32.593 | 28 | Sumber tabel fakta dan `dim_profil_siswa` |
| `clean_mata_kuliah.csv` | courses | 22 | 3 | Sumber `dim_mata_kuliah_periode` |
| `clean_asesmen.csv` | assessments | 206 | 6 | Sumber `dim_asesmen` |
| `clean_situs_vle.csv` | vle | 6.364 | 6 | Sumber `dim_situs_vle` |
| `clean_periode.csv` | code_presentation | 4 | 3 | Sumber `dim_periode` |
| `clean_hasil.csv` | final_result | 4 | 3 | Sumber `dim_hasil_akhir` |

Grain `clean_siswa_periode`: satu baris = satu siswa × satu mata kuliah × satu periode.
Kunci grain (`id_siswa` + `kode_mata_kuliah` + `kode_periode`) unik 32.593 dari 32.593.

## 2. Definisi kolom

### clean_siswa_periode

Status: terverifikasi. Kolom `imd_band` sudah diganti `kelompok_imd`. Tidak ada nilai `?`.

| Kolom | Tipe | Arti | Aturan kosong |
|---|---|---|---|
| `id_siswa` | BIGINT | ID siswa | Tidak ada yang kosong |
| `kode_mata_kuliah` | VARCHAR | Kode mata kuliah (AAA–GGG) | Tidak ada yang kosong |
| `kode_periode` | VARCHAR | Kode periode (2013B, 2013J, 2014B, 2014J) | Tidak ada yang kosong |
| `jenis_kelamin` | VARCHAR | `M` = laki-laki, `F` = perempuan | Tidak ada yang kosong |
| `wilayah` | VARCHAR | Wilayah domisili, nama asli Inggris | Tidak ada yang kosong |
| `pendidikan_tertinggi` | VARCHAR | Pendidikan terakhir, nama asli Inggris | Tidak ada yang kosong |
| `kelompok_imd` | VARCHAR | Rentang IMD + `Tidak Diketahui` | `Tidak Diketahui` = 1.111 baris |
| `kelompok_usia` | VARCHAR | `0-35`, `35-55`, `55<=` | Tidak ada yang kosong |
| `jumlah_percobaan_sebelumnya` | BIGINT | Jumlah percobaan sebelumnya | Tidak ada yang kosong |
| `sks_diambil` | BIGINT | SKS yang diambil | Tidak ada yang kosong |
| `disabilitas` | VARCHAR | `Y` = ya, `N` = tidak | Tidak ada yang kosong |
| `hasil_akhir` | VARCHAR | `Pass`, `Fail`, `Withdrawn`, `Distinction` | Tidak ada yang kosong |
| `hari_registrasi` | BIGINT | Hari pendaftaran relatif ke mulai kuliah | Kosong = 45 baris, data tidak tersedia |
| `hari_batal` | BIGINT | Hari pembatalan relatif ke mulai kuliah | Kosong = tidak membatalkan (22.521 baris) |
| `batal_sebelum_minggu4` | BIGINT | 1 = batal sebelum hari ke-34 | Tidak ada yang kosong. Total = 5.343 |
| `batal_sebelum_minggu8` | BIGINT | 1 = batal sebelum hari ke-62 | Tidak ada yang kosong. Total = 6.291 |
| `total_klik` | BIGINT | Total klik di VLE | Kosong = tanpa klik (3.365 baris) |
| `hari_aktif` | BIGINT | Jumlah hari aktif | Kosong mengikuti `total_klik` |
| `hari_klik_pertama` | BIGINT | Hari klik pertama | Kosong mengikuti `total_klik` |
| `hari_klik_terakhir` | BIGINT | Hari klik terakhir | Kosong mengikuti `total_klik` |
| `klik_minggu4` | BIGINT | Klik kumulatif s.d. hari ke-34 | Terisi = 28.900 baris |
| `klik_minggu8` | BIGINT | Klik kumulatif s.d. hari ke-62 | Terisi = 29.119 baris |
| `n_kumpul` | BIGINT | Jumlah pengumpulan asesmen | Kosong = tanpa pengumpulan (6.750 baris) |
| `rata_score` | DOUBLE | Rata-rata score 0–100 | Kosong bila tanpa pengumpulan. Kosong padahal ada kumpul = 23 baris |
| `n_score_null` | BIGINT | Jumlah score kosong | Total = 173 |
| `n_terlambat` | BIGINT | Jumlah pengumpulan terlambat | Total = 49.318 |
| `n_banked` | BIGINT | Jumlah nilai bawaan (`is_banked` = 1) | Total = 1.909 |
| `rata_berbobot` | DOUBLE | Rata-rata score berbobot | Terisi = 23.484 baris. Kosong = tanpa pengumpulan atau semua bobot nol |

### clean_mata_kuliah

Status: terverifikasi. Kunci (`kode_mata_kuliah` + `kode_periode`) unik 22 dari 22.

| Kolom | Tipe | Arti |
|---|---|---|
| `kode_mata_kuliah` | VARCHAR | Kode mata kuliah |
| `kode_periode` | VARCHAR | Kode periode |
| `lama_periode_hari` | BIGINT | Durasi periode dalam hari |

### clean_asesmen

Status: terverifikasi. `id_asesmen` unik 206 dari 206. Spasi trailing sudah di-trim.

| Kolom | Tipe | Arti | Aturan kosong |
|---|---|---|---|
| `id_asesmen` | BIGINT | ID asesmen | Tidak ada yang kosong |
| `kode_mata_kuliah` | VARCHAR | Kode mata kuliah | Tidak ada yang kosong |
| `kode_periode` | VARCHAR | Kode periode | Tidak ada yang kosong |
| `jenis_asesmen` | VARCHAR | `TMA` (106), `CMA` (76), `Exam` (24) | Tidak ada yang kosong |
| `hari_tenggat` | BIGINT | Hari tenggat relatif ke mulai kuliah | Kosong = 11 baris, semuanya `Exam` |
| `bobot` | DOUBLE | Bobot asesmen | Tidak ada yang kosong |

### clean_situs_vle

Status: terverifikasi. `id_situs` unik 6.364 dari 6.364.

| Kolom | Tipe | Arti | Aturan kosong |
|---|---|---|---|
| `id_situs` | BIGINT | ID situs VLE | Tidak ada yang kosong |
| `kode_mata_kuliah` | VARCHAR | Kode mata kuliah | Tidak ada yang kosong |
| `kode_periode` | VARCHAR | Kode periode | Tidak ada yang kosong |
| `jenis_aktivitas` | VARCHAR | Jenis aktivitas, 20 nilai | Tidak ada yang kosong |
| `minggu_dari` | BIGINT | Minggu mulai tayang | Kosong = 5.243 baris, jadwal tidak tersedia |
| `minggu_sampai` | BIGINT | Minggu selesai tayang | Kosong mengikuti `minggu_dari` |

### clean_periode

Status: terverifikasi. `kode_periode` unik 4 dari 4.

| Kolom | Tipe | Arti |
|---|---|---|
| `kode_periode` | VARCHAR | Kode periode |
| `tahun` | BIGINT | Tahun (2013, 2014) |
| `bulan_mulai` | VARCHAR | `Februari` untuk B, `Oktober` untuk J |

### clean_hasil

Status: terverifikasi. Jumlah baris = 4. Baris `berisiko` = 1 ada 2 baris.

| Kolom | Tipe | Arti |
|---|---|---|
| `hasil_akhir` | VARCHAR | Nilai asli: `Pass`, `Fail`, `Withdrawn`, `Distinction` |
| `kategori` | VARCHAR | Label Indonesia |
| `berisiko` | BIGINT | 1 = berisiko (Fail, Withdrawn). 0 = tidak berisiko |

## 3. Pemetaan nilai final

### Hasil akhir

Status: terverifikasi.

| `hasil_akhir` | `kategori` | `berisiko` |
|---|---|---|
| Pass | Lulus | 0 |
| Distinction | Lulus | 0 |
| Fail | Tidak lulus | 1 |
| Withdrawn | Mengundurkan diri | 1 |

Distribusi di fakta: Pass (12.361), Withdrawn (10.156), Fail (7.052), Distinction (3.024).

### Kode periode kuliah

Status: terverifikasi.

| Kode | Tahun | Bulan mulai |
|---|---|---|
| 2013B | 2013 | Februari |
| 2013J | 2013 | Oktober |
| 2014B | 2014 | Februari |
| 2014J | 2014 | Oktober |

Aturan: huruf B = mulai Februari. Huruf J = mulai Oktober.
Distribusi di fakta: 2013B (4.684), 2013J (8.845), 2014B (7.804), 2014J (11.260).

### Jenis asesmen

Status: terverifikasi.

| Nilai | Arti |
|---|---|
| TMA | Tugas dinilai tutor |
| CMA | Tugas dinilai komputer |
| Exam | Ujian akhir |

### Jenis kelamin

Status: terverifikasi.

| Nilai | Arti | Jumlah di fakta |
|---|---|---|
| M | Laki-laki | 17.875 |
| F | Perempuan | 14.718 |

### Pendidikan tertinggi

Status: terverifikasi. Nama asli Inggris dipertahankan.

| Nilai | Jumlah di fakta |
|---|---|
| A Level or Equivalent | 14.045 |
| Lower Than A Level | 13.158 |
| HE Qualification | 4.730 |
| No Formal quals | 347 |
| Post Graduate Qualification | 313 |

### Kelompok usia

Status: terverifikasi. Nilai asli dipertahankan.

| Nilai | Jumlah di fakta |
|---|---|
| 0-35 | 22.944 |
| 35-55 | 9.433 |
| 55<= | 216 |

### Disabilitas

Status: terverifikasi.

| Nilai | Arti | Jumlah di fakta |
|---|---|---|
| N | Tidak | 29.429 |
| Y | Ya | 3.164 |

### Kelompok IMD

Status: terverifikasi. Rentang persen asli dipertahankan. Nilai kosong diisi `Tidak Diketahui`.

| Nilai | Jumlah di fakta |
|---|---|
| 0-10% | 3.311 |
| 10-20% | 3.516 |
| 20-30% | 3.654 |
| 30-40% | 3.539 |
| 40-50% | 3.256 |
| 50-60% | 3.124 |
| 60-70% | 2.905 |
| 70-80% | 2.879 |
| 80-90% | 2.762 |
| 90-100% | 2.536 |
| Tidak Diketahui | 1.111 |

### Wilayah

Status: terverifikasi. Nama asli Inggris dipertahankan. Ada 13 wilayah. Terbanyak Scotland (3.446).

### Jenis aktivitas VLE

Status: terverifikasi. Nilai asli dipertahankan. Ada 20 jenis. Terbanyak `resource` (2.660 situs).

## 4. Aturan baca dan integritas

- File bersih tidak memakai `?` untuk kosong. Sel kosong dibaca sebagai NULL.
- Baca file dengan `read_csv` bawaan DuckDB tanpa `nullstr='?'`.
- Spasi trailing sudah di-trim. Nilai kategori tidak mengandung `?`.
- Integritas 0 pelanggaran: fakta menunjuk `clean_mata_kuliah`, `clean_periode`, `clean_hasil`. Asesmen dan situs VLE menunjuk `clean_mata_kuliah`.
- Kolom numerik yang kosong tetap NULL, tidak diisi 0. Bedakan "tanpa klik" dari "klik nol". Bedakan "tanpa pengumpulan" dari "nilai nol".
- `clean_periode`: `tahun` dan `bulan_mulai` terisi untuk keempat baris. Pemetaan B = Februari dan J = Oktober masih perlu diverifikasi di dokumentasi OULAD.
