# Tentang Data - OULAD

Dokumen ini merangkum hasil EDA. Kode lengkap ada di `notebooks/eda_tubes_dwbi.ipynb`.
Dokumen ini memakai kalimat pendek. Satu kalimat memuat satu informasi.

## 1. Sumber dataset

- Nama: OULAD (Open University Learning Analytics Dataset).
- Pemilik: Open University, Inggris. Data tahun 2013-2014.
- Lisensi: CC-BY 4.0. Sitasi wajib dicantumkan.
- Sitasi: Kuzilek, Hlosta, Zdrahal. Scientific Data 4:170171, 2017.

## 2. Grain dan istilah

- Satu baris = satu siswa × satu mata kuliah × satu periode kuliah.
- Kunci grain: `id_student` + `code_module` + `code_presentation`.
- Nama kolom asli dipakai di seluruh EDA. Penggantian nama dilakukan pada tahap ETL.

| Istilah asli | Istilah umum |
|---|---|
| module | mata kuliah |
| presentation | periode kuliah |
| registration | pengambilan mata kuliah |
| VLE | platform belajar online |

## 3. Isi dataset

| Tabel | Baris | Kolom | Ukuran |
|---|---|---|---|
| courses | 22 | 3 | 0,00 MB |
| assessments | 206 | 6 | 0,01 MB |
| vle | 6.364 | 6 | 0,26 MB |
| studentInfo | 32.593 | 12 | 3,30 MB |
| studentRegistration | 32.593 | 5 | 1,08 MB |
| studentAssessment | 173.912 | 5 | 5,43 MB |
| studentVle | 10.655.280 | 6 | 432,81 MB |

- Total: 7 file, 442,9 MB, 10.900.970 baris.
- studentVle memuat 97,7% baris. Jangan muat studentVle dengan `pd.read_csv`.
- Baca studentVle dengan DuckDB langsung dari file CSV.

## 4. Aturan baca file

- Nilai kosong di file CSV dikodekan sebagai `?`. Sel tidak dibiarkan kosong.
- Baca semua file dengan `nullstr='?'`.
- Tanpa aturan ini, kolom kosong terbaca sebagai teks. Nilai kosong tidak terdeteksi.

## 5. Nilai kosong

| Tabel.kolom | Kosong | Persen | Arti |
|---|---|---|---|
| studentInfo.imd_band | 1.111 | 3,41% | Data tidak tersedia |
| studentRegistration.date_registration | 45 | 0,14% | Data tidak tersedia |
| studentRegistration.date_unregistration | 22.521 | 69,10% | Siswa tidak membatalkan |
| studentAssessment.score | 173 | 0,10% | Nilai tidak tersedia |
| assessments.date | 11 | 5,34% | Semua baris jenis Exam |
| vle.week_from | 5.243 | 82,39% | Jadwal tidak tersedia |
| vle.week_to | 5.243 | 82,39% | Jadwal tidak tersedia |

- Kolom lain tidak punya nilai kosong.
- Tidak ada baris duplikat penuh di enam tabel kecil.

## 6. Nilai kategori

- `final_result`: Distinction (3.024), Fail (7.052), Pass (12.361), Withdrawn (10.156).
- `gender`: F (14.718), M (17.875).
- `highest_education`: 5 nilai. Terbanyak A Level or Equivalent (14.045).
- `age_band`: 0-35 (22.944), 35-55 (9.433), 55<= (216).
- `disability`: N (29.429), Y (3.164).
- `assessment_type`: TMA (106), CMA (76), Exam (24).
- `code_presentation`: 2013B, 2013J, 2014B, 2014J.
- `region`: 13 wilayah. Tidak ada nilai kosong.
- `activity_type`: 20 jenis. Terbanyak resource (2.660 situs).
- Anomali format: `imd_band` berisi `10-20` tanpa tanda `%`. 88,83% baris memakai `%`.

## 7. Outlier

Metode: IQR (batas bawah Q1 - 1,5 × IQR, batas atas Q3 + 1,5 × IQR).

| Kolom | Di luar batas | Persen |
|---|---|---|
| studentAssessment.score | 3.813 | 2,19% |
| assessments.weight | 24 | 11,65% |
| studentInfo.studied_credits | 350 | 1,07% |
| studentInfo.num_of_prev_attempts | 4.172 | 12,80% |

- `score` tetap dalam rentang 0-100. Tidak ada nilai di luar rentang.
- `sum_click` maksimum 6.977. Persentil 99 hanya 34. Nilai maksimum jauh dari sebaran umum.
- 19 dari 22 kombinasi mata kuliah + periode punya total `weight` bukan 100. Jenis Exam memakai bobot 100 terpisah.

## 8. Grain dan relasi

- Kunci grain unik di studentInfo (32.593 dari 32.593). Tidak ada duplikat.
- Kunci grain unik di studentRegistration (32.593 dari 32.593). Tidak ada duplikat.
- Jumlah baris studentInfo sama dengan studentRegistration. Selisih 0.
- Tidak ada kombinasi yang hilang di kedua arah.
- Tidak ada `id_assessment` yatim di studentAssessment.
- 18 assessment tidak punya pengumpulan siswa.
- 72 siswa punya atribut demografi berbeda antar baris. Contoh: `age_band` berubah antar periode.
- 3.538 dari 28.785 siswa punya lebih dari satu baris. Kondisi ini sesuai definisi grain.

## 9. Profil studentVle

- Jumlah baris: 10.655.280.
- Rentang `date`: -25 sampai 269. Satuan: hari relatif terhadap mulai kuliah.
- Nilai `date` negatif berarti interaksi terjadi sebelum kuliah mulai.
- `sum_click`: minimum 1, rata-rata 3,72, median 2, p95 12, p99 34, maksimum 6.977.
- `id_student` unik: 26.074. `id_site` unik: 6.268 dari 6.364 situs di tabel vle.
- 96 situs tidak pernah diklik.
- Tidak ada `id_site` yatim. Tidak ada kombinasi siswa yatim.
- 3.365 dari 32.593 pendaftaran (10,32%) tidak punya data klik. Bedakan kondisi ini dari klik nol. Isi dengan NULL, bukan 0.

## 10. Uji agregasi

- Sampel: CCC 2014J. Pendaftar: 2.498.
- Agregasi ke grain menghitung: total klik, jumlah hari aktif, hari akses pertama, hari akses terakhir.
- Waktu agregasi: di bawah 3 detik. Waktu join ke vle: di bawah 2 detik.
- Baris hasil sama dengan baris studentInfo sampel (2.498). Tidak ada baris hilang.
- 196 baris (7,85%) tidak punya klik. Pola ini aman untuk data penuh.
- Klik tertinggi per jenis aktivitas pada sampel: quiz, homepage, forumng.

## 11. Hubungan awal

Hubungan di bawah ini bersifat deskriptif. Data belum cukup untuk simpulan sebab akibat.

- Proporsi `final_result` menurut `gender` hampir sama. Perbedaan di bawah 2 poin persen.
- Kelompok usia 55<= punya proporsi Pass tertinggi (42,59%). Jumlah siswa hanya 216.
- Rata-rata total klik tertinggi: Distinction (2.562). Terendah: Withdrawn (370).
- Siswa tanpa percobaan sebelumnya punya proporsi Distinction tertinggi (10,05%).
- Siswa dengan 1-2 percobaan sebelumnya punya proporsi Fail di atas 30%.

## 12. Batasan peran Analis Data

- Notebook EDA hanya melakukan EDA. Tidak ada fakta, dimensi, atau DDL yang dibuat.
- Penggantian nama kolom dan nama tabel final ditentukan pada tahap ETL oleh Arsitek DW.

## 13. Keputusan yang perlu dibahas dengan tim

1. Cara menangani siswa yang atribut demografinya berbeda antar baris.
2. Nilai pengganti untuk kolom kategori yang kosong.
3. Perlakuan baris studentAssessment tanpa nilai score.
4. Batas wajar untuk outlier score, studied_credits, dan sum_click.
5. Penyeragaman format imd_band dan kolom kategori lain.
6. Penerimaan pembagian data utama dan data pendukung.
7. Batas minggu untuk fitur prediksi.
8. Keputusan fakta mingguan setelah EDA selesai.
9. Nama tabel final. Ini wewenang Arsitek DW.
