# Tentang Data - OULAD

Dokumen ini merangkum hasil EDA raw dan data clean. Kode raw ada di `notebooks/eda_tubes_dwbi.ipynb`. Kode clean ada di `notebooks/eda_clean.ipynb`.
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

## 12. Risiko kebocoran data pada studentRegistration

- 99,08% siswa Withdrawn punya `date_unregistration` terisi.
- 99,91% baris dengan `date_unregistration` terisi berakhir Withdrawn.
- Pengecualian hanya 9 baris Fail terisi dan 93 baris Withdrawn kosong.
- Kolom `date_unregistration` hampir sama dengan label Withdrawn. Jangan pakai kolom ini sebagai fitur.

| Ukuran | Hari |
|---|---|
| Minimum | -365 |
| p25 | -2 |
| Median | 27 |
| p75 | 109 |
| p95 | 202 |
| Maksimum | 444 |

- Nilai negatif berarti pembatalan terjadi sebelum kuliah mulai.

| Akhir minggu | Cutoff hari | Sudah batal | Persen |
|---|---|---|---|
| 0 | 6 | 3.397 | 10,42% |
| 1 | 13 | 4.465 | 13,70% |
| 2 | 20 | 4.680 | 14,36% |
| 3 | 27 | 5.040 | 15,46% |
| 4 | 34 | 5.343 | 16,39% |
| 8 | 62 | 6.291 | 19,30% |

- Batas minggu 4 harus mengeluarkan 5.343 siswa dari data prediksi. Batas minggu 8 mengeluarkan 6.291 siswa.
- Mendaftar setelah cutoff hampir tidak terjadi: 15 siswa pada minggu 4, 8 siswa pada minggu 8.
- 234 siswa mendaftar setelah hari ke-0. 45 baris `date_registration` kosong.

## 13. Fitur dari studentAssessment

- Gabung studentAssessment dengan assessments lewat `id_assessment`. Agregasi ke grain memakai info mata kuliah dari assessments.
- Terlambat = `date_submitted` > `date`. Assessment tanpa `date` (jenis Exam) diabaikan.
- 49.318 dari 173.912 pengumpulan (28,36%) terlambat. 1.909 pengumpulan memakai nilai bawaan (`is_banked` = 1).

| Fitur | Rata-rata | Median | Maksimum | NULL |
|---|---|---|---|---|
| rata_score | 72,77 | 76,00 | 100,0 | 23 |
| n_kumpul | 6,73 | 7,00 | 14,0 | 0 |
| n_score_null | 0,01 | 0,00 | 3,0 | 0 |
| n_terlambat | 1,91 | 1,00 | 12,0 | 0 |
| n_banked | 0,07 | 0,00 | 12,0 | 0 |
| rata_berbobot | 69,70 | 72,03 | 100,0 | 2.359 |

- 25.843 pendaftaran punya pengumpulan. 6.750 pendaftaran (20,71%) tidak punya pengumpulan. Fitur mereka NULL, bukan 0.
- Rata-rata berbobot NULL pada 2.359 pendaftaran. Rinciannya: 23 pendaftaran karena semua score NULL, dan 2.336 pendaftaran karena semua score yang ada berasal dari asesmen berbobot nol.
- 56 asesmen berbobot nol. Sebaran: FFF 28 asesmen, GGG 27 asesmen, BBB 1 asesmen.
- Bobot tidak pernah kosong. Rata-rata berbobot bisa dihitung jika penyebut tidak nol.

| final_result | n | rata_score | rata_kumpul | rata_terlambat | tanpa_fitur |
|---|---|---|---|---|---|
| Distinction | 3.024 | 88,49 | 8,71 | 1,97 | 0 |
| Fail | 7.052 | 64,23 | 4,94 | 1,84 | 1.284 |
| Pass | 12.361 | 76,18 | 8,58 | 2,22 | 3 |
| Withdrawn | 10.156 | 64,11 | 2,79 | 1,15 | 5.463 |

| Cakupan | Pendaftaran | Persen |
|---|---|---|
| Penuh | 25.843 | 79,29% |
| Minggu 4 (hari 0-34) | 23.152 | 71,03% |
| Minggu 8 (hari 0-62) | 25.490 | 78,21% |

- Batas minggu 8 hampir menyamai cakupan penuh. Batas minggu 4 kehilangan sekitar 8% pendaftaran.

## 14. Profil klik per minggu

- Minggu = floor(`date` / 7). `date` negatif = sebelum kuliah.
- Siswa aktif = kombinasi grain yang punya klik pada minggu itu.

| Minggu | Pendaftar aktif | Total klik | Rata-rata per aktif |
|---|---|---|---|
| Sebelum kuliah | 23.809 | 2.147.947 | 90,22 |
| 0 | 23.658 | 2.013.077 | 85,09 |
| 1 | 23.168 | 1.797.648 | 77,59 |
| 2 | 23.822 | 2.307.080 | 96,85 |
| 3 | 22.135 | 1.663.598 | 75,16 |
| 4 | 21.661 | 1.505.334 | 69,50 |
| 5 | 20.361 | 1.228.901 | 60,36 |
| 6 | 20.237 | 1.350.506 | 66,73 |
| 7 | 19.888 | 1.287.543 | 64,74 |
| 8 | 18.390 | 930.074 | 50,57 |

- Aktivitas tertinggi pada minggu 2. Aktivitas menurun pada minggu-minggu berikutnya.
- 23.809 pendaftaran sudah aktif sebelum kuliah mulai.

| Akhir minggu | Cutoff hari | Punya klik | Persen |
|---|---|---|---|
| 1 | 13 | 28.015 | 85,95% |
| 2 | 20 | 28.567 | 87,65% |
| 3 | 27 | 28.774 | 88,28% |
| 4 | 34 | 28.900 | 88,67% |
| 8 | 62 | 29.119 | 89,34% |

- Klik sebelum kuliah ikut terhitung pada angka kumulatif.

| final_result | n | Rata klik s.d. minggu 4 | Tanpa klik | Rata klik s.d. minggu 8 | Tanpa klik |
|---|---|---|---|---|---|
| Distinction | 3.024 | 649,71 | 17 | 946,42 | 7 |
| Fail | 7.052 | 272,35 | 506 | 369,42 | 420 |
| Pass | 12.361 | 471,82 | 113 | 687,20 | 39 |
| Withdrawn | 10.156 | 270,37 | 3.057 | 343,97 | 3.008 |

- Rata-rata dihitung dari pendaftaran yang punya klik. Kolom tanpa klik menunjukkan jumlah yang dikecualikan dari rata-rata.
- Perkiraan baris tabel fakta mingguan: 603.247. Nilai ini 18,5 kali tabel grain (32.593).
- Tiap kueri agregasi mingguan berjalan di bawah 7 detik.

## 15. Ketentuan penanganan data

1. Demografi berbeda antar baris. Atribut demografi disimpan di dimensi profil siswa.
   Tiap baris fakta menunjuk profil pada periodenya. Terdampak: 72 siswa.
2. Kategori kosong. Diisi `Tidak Diketahui`. Kolom numerik tetap NULL.
3. score kosong. Tetap NULL, tidak diisi 0. Baris tetap disimpan.
   Fitur tanpa pengumpulan juga NULL. Penanda "tidak ada pengumpulan" ditambah di tahap mining.
4. Outlier. Tidak dibuang dari warehouse. `num_of_prev_attempts` berisi nilai sah.
   Penanganan `sum_click` dilakukan di tahap mining.
5. Format. `imd_band` memakai tanda `%`. Spasi dan huruf besar-kecil kategori dirapikan.
   Terjemahan label bersifat opsional, untuk dashboard.
6. Data utama: studentInfo, studentRegistration, studentAssessment, studentVle.
   Data pendukung: courses, assessments, vle.
7. Batas minggu fitur prediksi. Model utama: akhir minggu 4 (hari 34). Pembanding: minggu 8.
   Siswa yang batal sebelum batas dikeluarkan. `date_unregistration` bukan fitur.
   Target prediksi diusulkan biner: berisiko (Fail + Withdrawn) atau tidak.
8. Fakta mingguan tidak dibuat. Klik sampai minggu 4 dan minggu 8 disimpan sebagai kolom di fakta utama.

---

# Bagian B — Data Clean (kode: `notebooks/eda_clean.ipynb`)

## 16. Sumber file clean

- Folder: `data_raw/data_clean/`.
- Hasil ETL T1–T5 dari OULAD raw tahun 2013-2014.
- Satu baris `clean_siswa_periode` = satu siswa × satu mata kuliah × satu periode.
- Kunci grain: `id_student` + `code_module` + `code_presentation`. Unik 32.593 dari 32.593.
- Skema campuran: nama asli (`id_student`, `code_module`, `gender`, `final_result`) + Indonesia (`kelompok_imd`, `n_kumpul_*`, `rata_berbobot_*`).
- Join fakta ke dimensi memakai pemetaan `code_module=kode_mata_kuliah`, `code_presentation=kode_periode`, `final_result=hasil_akhir`.

| File | Baris | Kolom |
|---|---|---|
| clean_siswa_periode | 32.593 | 36 |
| clean_mata_kuliah | 22 | 3 |
| clean_asesmen | 206 | 6 |
| clean_situs_vle | 6.364 | 6 |
| clean_periode | 4 | 3 |
| clean_hasil | 4 | 3 |

- `rata_score` bertipe BIGINT. `rata_berbobot`, `rata_score_minggu*`, `rata_berbobot_minggu*` bertipe DOUBLE.

## 17. Aturan baca dan nilai kosong clean

- Sel kosong dibaca sebagai NULL. Baca dengan `read_csv` bawaan DuckDB tanpa `nullstr='?'`.
- Tidak ada nilai `?` di kolom kategori. Kolom numerik kosong tetap NULL.
- `total_klik` kosong = 3.365 baris. `n_kumpul` kosong = 6.750 baris.
- `date_registration` kosong = 45 baris. `date_unregistration` kosong = 22.521 baris.
- NULL tertinggi: `rata_berbobot_minggu4` 34,67%, `rata_score_minggu4` 29,01%.
- 11 kolom 0 NULL. 10 cek logika = 0 pelanggaran.

## 18. Kategori dan profil numerik clean

- `final_result`: Pass (12.361), Withdrawn (10.156), Fail (7.052), Distinction (3.024). Sama dengan EDA raw.
- Outlier dipertahankan: `total_klik` maks 24.139, p99 8.033, median 740. `num_of_prev_attempts` ≥4 hanya 56 baris.
- Pola kosong: Withdrawn tanpa klik 29,42% dan tanpa kumpul 53,79%. Pass/Distinction ~0.
- GGG `rata_berbobot` NULL semua. FFF klik tertinggi.

## 19. Window minggu 4 dan 8

- Minggu 4 = `date_submitted` ≤ 34. Minggu 8 = ≤ 62. Tanpa batas bawah.
- Cakupan: penuh 25.843 (79,29%), minggu 8 = 25.490 (78,21%), minggu 4 = 23.152 (71,03%).
- `rata_berbobot_minggu4` terisi 21.293. `rata_berbobot_minggu8` terisi 23.327.
- `tot_terlambat`: penuh 49.318, minggu 4 = 5.882, minggu 8 = 13.139.

## 20. Target dan fitur

- Berisiko (Fail+Withdrawn) = 17.208 dari 32.593 (52,8%). Setelah saring batal: W4 43,54%, W8 41,51%.
- Rata W4: klik Distinction 649,7 vs Withdrawn 270,4. `rata_berbobot_minggu4` Distinction 88,3 vs Withdrawn 66,2.
- Korelasi kembar: `klik_minggu4–klik_minggu8` 0,97. `rata_score_minggu4–rata_berbobot_minggu4` 0,98. Pilih satu dari tiap pasangan.
- Bocor: 10.063 dari 10.072 `date_unregistration` terisi adalah Withdrawn. Kolom penuh-periode + `date_unregistration` bukan fitur.

## 21. Star schema dan KPI clean

- Profil unik 28.857. Siswa >1 baris 3.538. Demografi berubah 72 siswa.
- 22 kombinasi matkul-periode siap jadi `dim_mata_kuliah_periode`.
- Contoh KPI: lulus tertinggi AAA 2013J 72,6%. Putus studi tertinggi CCC 2014B 46,4%.
- Integritas 5 join = 0 pelanggaran.
