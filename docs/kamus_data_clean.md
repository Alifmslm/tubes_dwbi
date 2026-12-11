# Kamus Data Bersih - OULAD

Dokumen ini mencatat definisi file `clean_*` hasil ETL T1–T5.
Dokumen ini memakai kalimat pendek. Satu kalimat memuat satu informasi.

Keterangan status:
- **Terverifikasi**: cocok dengan file bersih. Dicek lewat validasi pada 10 Des 2026.
- **Terverifikasi 11 Des 2026**: skema `clean_siswa_periode` dicek ulang. Sekarang 36 kolom (campuran nama asli + Indonesia) + 8 kolom window baru. Angka window: cek query window 11 Des 2026.
- Hasil validasi: 42 pengecekan, 0 SALAH (skema lama 28 kolom). Validasi window baru: 0 inkonsisten, 0 urutan salah.

Lokasi file: `data_raw/data_clean/`.
Catatan nama: file hasil akhir bernama `clean_hasil.csv`. Dokumen rencana menulis `clean_hasil_akhir.csv`.

## 1. Daftar file

| File | Sumber | Baris | Kolom | Peran di DW |
|---|---|---|---|---|
| `clean_siswa_periode.csv` | studentInfo + studentRegistration + studentVle + studentAssessment | 32.593 | 36 | Sumber tabel fakta dan `dim_profil_siswa` |
| `clean_mata_kuliah.csv` | courses | 22 | 3 | Sumber `dim_mata_kuliah_periode` |
| `clean_asesmen.csv` | assessments | 206 | 6 | Sumber `dim_asesmen` |
| `clean_situs_vle.csv` | vle | 6.364 | 6 | Sumber `dim_situs_vle` |
| `clean_periode.csv` | code_presentation | 4 | 3 | Sumber `dim_periode` |
| `clean_hasil.csv` | final_result | 4 | 3 | Sumber `dim_hasil_akhir` |

Grain `clean_siswa_periode`: satu baris = satu siswa × satu mata kuliah × satu periode.
Kunci grain (`id_student` + `code_module` + `code_presentation`) unik 32.593 dari 32.593.

## 2. Definisi kolom

### clean_siswa_periode

Status: terverifikasi 11 Des 2026. 36 kolom. Nama campuran dipertahankan. Tidak ada nilai `?`.

| Kolom | Tipe | Arti | Aturan kosong |
|---|---|---|---|
| `id_student` | BIGINT | ID siswa | Tidak ada yang kosong |
| `code_module` | VARCHAR | Kode mata kuliah (AAA–GGG) | Tidak ada yang kosong |
| `code_presentation` | VARCHAR | Kode periode (2013B, 2013J, 2014B, 2014J) | Tidak ada yang kosong |
| `gender` | VARCHAR | `M` = laki-laki, `F` = perempuan | Tidak ada yang kosong |
| `region` | VARCHAR | Wilayah domisili, nama asli Inggris | Tidak ada yang kosong |
| `highest_education` | VARCHAR | Pendidikan terakhir, nama asli Inggris | Tidak ada yang kosong |
| `kelompok_imd` | VARCHAR | Rentang IMD + `Tidak Diketahui` | `Tidak Diketahui` = 1.111 baris |
| `age_band` | VARCHAR | `0-35`, `35-55`, `55<=` | Tidak ada yang kosong |
| `num_of_prev_attempts` | BIGINT | Jumlah percobaan sebelumnya | Tidak ada yang kosong |
| `studied_credits` | BIGINT | SKS yang diambil | Tidak ada yang kosong |
| `disability` | VARCHAR | `Y` = ya, `N` = tidak | Tidak ada yang kosong |
| `final_result` | VARCHAR | `Pass`, `Fail`, `Withdrawn`, `Distinction` | Tidak ada yang kosong |
| `date_registration` | BIGINT | Hari pendaftaran relatif ke mulai kuliah | Kosong = 45 baris |
| `date_unregistration` | BIGINT | Hari pembatalan relatif ke mulai kuliah | Kosong = tidak membatalkan (22.521 baris) |
| `batal_sebelum_minggu4` | BIGINT | 1 = batal sebelum hari ke-34 | Total = 5.343 |
| `batal_sebelum_minggu8` | BIGINT | 1 = batal sebelum hari ke-62 | Total = 6.291 |
| `total_klik` | BIGINT | Total klik di VLE | Kosong = tanpa klik (3.365 baris) |
| `hari_aktif` | BIGINT | Jumlah hari aktif | Kosong mengikuti `total_klik` |
| `hari_pertama` | BIGINT | Hari klik pertama | Kosong mengikuti `total_klik` |
| `hari_terakhir` | BIGINT | Hari klik terakhir | Kosong mengikuti `total_klik` |
| `klik_minggu4` | BIGINT | Klik kumulatif s.d. hari ke-34 | Terisi = 28.900 baris |
| `klik_minggu8` | BIGINT | Klik kumulatif s.d. hari ke-62 | Terisi = 29.119 baris |
| `n_kumpul` | BIGINT | Jumlah pengumpulan asesmen penuh | Kosong = tanpa pengumpulan (6.750 baris) |
| `rata_score` | BIGINT | Rata-rata score (belum desimal) | Kosong = 6.773 baris. Kosong padahal ada kumpul = 23 baris |
| `n_score_null` | BIGINT | Jumlah score kosong | Total = 173 |
| `n_terlambat` | BIGINT | Jumlah pengumpulan terlambat penuh | Total = 49.318 |
| `n_banked` | BIGINT | Jumlah nilai bawaan (`is_banked` = 1) | Total = 1.909 |
| `rata_berbobot` | DOUBLE | Rata-rata score berbobot penuh | Terisi = 23.484 baris |
| `n_kumpul_minggu4` | BIGINT | Jumlah kumpul s.d. hari ke-34 | Terisi = 23.152 baris |
| `n_terlambat_minggu4` | BIGINT | Jumlah terlambat s.d. hari ke-34 | Total = 5.882. Kosong mengikuti `n_kumpul_minggu4` |
| `rata_score_minggu4` | DOUBLE | Rata-rata score s.d. hari ke-34 | Terisi = 23.137 baris |
| `rata_berbobot_minggu4` | DOUBLE | Rata-rata berbobot s.d. hari ke-34 | Terisi = 21.293 baris |
| `n_kumpul_minggu8` | BIGINT | Jumlah kumpul s.d. hari ke-62 | Terisi = 25.490 baris |
| `n_terlambat_minggu8` | BIGINT | Jumlah terlambat s.d. hari ke-62 | Total = 13.139. Kosong mengikuti `n_kumpul_minggu8` |
| `rata_score_minggu8` | DOUBLE | Rata-rata score s.d. hari ke-62 | Terisi = 25.472 baris |
| `rata_berbobot_minggu8` | DOUBLE | Rata-rata berbobot s.d. hari ke-62 | Terisi = 23.327 baris |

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
