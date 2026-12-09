# Kamus Data dan Pemetaan - OULAD

Dokumen ini mencatat pemetaan nama dan nilai untuk tahap transform ETL.

Keterangan status:
- **Terverifikasi**: sesuai halaman resmi dataset (https://analyse.kmi.open.ac.uk/open_dataset).
- **Terverifikasi (EDA)**: cocok dengan nilai di file. Dicek lewat EDA pada 9 Des 2026.
- **Draf**: belum dicek di data. Verifikasi saat EDA.

## 1. Istilah umum

| Istilah asli | Istilah umum |
|---|---|
| module | mata kuliah |
| presentation | periode kuliah |
| registration | pengambilan mata kuliah |
| VLE | platform belajar online |

## 2. Pemetaan nama kolom

Status: terverifikasi untuk nama kolom asli. Nama baru adalah usulan. Nama final ditentukan bersama Arsitek DW.

### studentInfo

| Kolom asli | Kolom baru |
|---|---|
| code_module | kode_mata_kuliah |
| code_presentation | kode_periode |
| id_student | id_siswa |
| gender | jenis_kelamin |
| region | wilayah |
| highest_education | pendidikan_terakhir |
| imd_band | kelompok_imd |
| age_band | kelompok_usia |
| num_of_prev_attempts | jumlah_percobaan_sebelumnya |
| studied_credits | sks_diambil |
| disability | disabilitas |
| final_result | hasil_akhir |

### studentRegistration

| Kolom asli | Kolom baru |
|---|---|
| code_module | kode_mata_kuliah |
| code_presentation | kode_periode |
| id_student | id_siswa |
| date_registration | hari_pengambilan |
| date_unregistration | hari_pembatalan |

### courses

| Kolom asli | Kolom baru |
|---|---|
| code_module | kode_mata_kuliah |
| code_presentation | kode_periode |
| module_presentation_length | durasi_hari |

Catatan: halaman resmi menulis `length`. Di file CSV kolomnya bernama `module_presentation_length`. Sudah diverifikasi saat EDA. Pakai nama dari file.

### assessments

| Kolom asli | Kolom baru |
|---|---|
| code_module | kode_mata_kuliah |
| code_presentation | kode_periode |
| id_assessment | id_asesmen |
| assessment_type | jenis_asesmen |
| date | hari_batas |
| weight | bobot |

### studentAssessment

| Kolom asli | Kolom baru |
|---|---|
| id_assessment | id_asesmen |
| id_student | id_siswa |
| date_submitted | hari_pengumpulan |
| is_banked | nilai_dibawa |
| score | nilai |

### vle

| Kolom asli | Kolom baru |
|---|---|
| id_site | id_situs |
| code_module | kode_mata_kuliah |
| code_presentation | kode_periode |
| activity_type | jenis_aktivitas |
| week_from | minggu_mulai |
| week_to | minggu_selesai |

### studentVle

| Kolom asli | Kolom baru |
|---|---|
| code_module | kode_mata_kuliah |
| code_presentation | kode_periode |
| id_student | id_siswa |
| id_site | id_situs |
| date | hari |
| sum_click | jumlah_klik |

## 3. Pemetaan nilai

### Kode periode kuliah

Status: terverifikasi (EDA). Format tahun + huruf B atau J. Daftar nilai cocok dengan file.

| Kode asli | Tahun | Bulan mulai |
|---|---|---|
| 2013B | 2013 | Februari |
| 2013J | 2013 | Oktober |
| 2014B | 2014 | Februari |
| 2014J | 2014 | Oktober |

Aturan: huruf B = mulai Februari. Huruf J = mulai Oktober.

### Jenis asesmen

Status: terverifikasi.

| Nilai asli | Label |
|---|---|
| TMA | Tugas dinilai tutor |
| CMA | Tugas dinilai komputer |
| Exam | Ujian akhir |

### Hasil akhir

Status: terverifikasi (EDA). Halaman resmi tidak mencantumkan daftar nilai. Empat nilai di tabel cocok dengan file. Tidak ada nilai kosong.

| Nilai asli | Label |
|---|---|
| Pass | Lulus |
| Fail | Tidak lulus |
| Withdrawn | Mengundurkan diri |
| Distinction | Lulus dengan pujian |

### Jenis kelamin

Status: terverifikasi (EDA). Dua nilai di tabel cocok dengan file. Tidak ada nilai kosong.

| Nilai asli | Label |
|---|---|
| M | Laki-laki |
| F | Perempuan |

### Pendidikan terakhir

Status: terverifikasi (EDA). Lima nilai di tabel cocok dengan file. Tidak ada nilai kosong.

| Nilai asli | Label |
|---|---|
| No Formal quals | Tanpa kualifikasi formal |
| Lower Than A Level | Di bawah A Level |
| A Level or Equivalent | A Level atau setara |
| HE Qualification | Pendidikan tinggi |
| Post Graduate Qualification | Pascasarjana |

### Kelompok usia

Status: terverifikasi (EDA). Pertahankan nilai asli: `0-35`, `35-55`, `55<=`. Tidak ada nilai kosong.

### Disabilitas

Status: terverifikasi (EDA). Dua nilai di tabel cocok dengan file. Tidak ada nilai kosong.

| Nilai asli | Label |
|---|---|
| Y | Ya |
| N | Tidak |

### Nilai yang dipertahankan

- `wilayah` (region): pertahankan nama asli. Ada 13 wilayah. Tidak ada nilai kosong.
- `kelompok_imd` (imd_band): pertahankan rentang persen asli. IMD adalah Index of Multiple Deprivation, indeks kemiskinan wilayah.
- `jenis_aktivitas` (activity_type): pertahankan nilai asli. Ada 20 jenis. Paling banyak `resource` (2.660 situs).

## 4. Catatan kondisi existing (hasil EDA, 9 Des 2026)

- Nilai kosong di file CSV dikodekan sebagai `?`, bukan sel kosong. Baca file dengan `nullstr='?'`.
- `kelompok_imd` punya 1.111 nilai kosong (3,41%). Nilai `10-20` tidak memakai tanda `%`. Sembilan nilai lain memakai `%`.
- `minggu_mulai` dan `minggu_selesai` (vle): masing-masing 5.243 dari 6.364 baris kosong (82,39%).
- `hari_batas` (assessments.date): 11 dari 206 baris kosong (5,34%). Jenis `Exam` tidak punya batas hari.
- `hari_pembatalan` (studentRegistration.date_unregistration): 22.521 dari 32.593 baris kosong (69,10%). Baris kosong berarti siswa tidak membatalkan.
- `nilai` (studentAssessment.score): 173 dari 173.912 baris kosong (0,10%).
- Kunci grain (`id_student` + `code_module` + `code_presentation`) unik di studentInfo dan studentRegistration. Tidak ada duplikat.
- Tidak ada ID yatim: `id_site`, kombinasi siswa, dan `id_assessment` semua berpasangan.
- 3.365 dari 32.593 pendaftaran (10,32%) tidak punya baris klik di studentVle.
- 72 siswa punya atribut demografi berbeda antar baris. Putuskan penanganannya bersama tim.