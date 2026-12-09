# Catatan Analis Data - Studi Kasus OULAD

## 1. Tentang dataset

- Sumber: Open University, Inggris. Data tahun 2013-2014.
- Isi: ±32 ribu siswa dan 22 periode kuliah.
- Lisensi: CC-BY 4.0. Sitasi wajib dicantumkan.
- Sitasi: Kuzilek, Hlosta, Zdrahal. Scientific Data 4:170171, 2017.
- Tautan unduh:
  - https://analyse.kmi.open.ac.uk/open_dataset
  - https://archive.ics.uci.edu/dataset/349
  - https://figshare.com/articles/OULAD_Open_University_Learning_Analytics_Dataset/5081998

## 2. Pembagian data

| Jenis | Tabel | Fungsi |
|---|---|---|
| Data utama | `studentInfo`, `studentRegistration`, `studentAssessment`, `assessments`, `courses` | Siswa, pendaftaran, nilai, dan hasil akhir |
| Data pendukung | `studentVle`, `vle` | Keterlibatan belajar online (klik, hari aktif, jenis aktivitas) |

- `studentVle` dan `vle` dihubungkan dengan `id_site`.

## 3. Grain data

- Grain adalah arti dari satu baris di tabel hasil.
- **Satu baris = satu siswa × satu mata kuliah × satu periode kuliah.**
- Satu siswa bisa punya banyak baris. Contoh: siswa mengambil dua mata kuliah, atau mengulang satu mata kuliah.
- Kunci grain: `id_student` + `code_module` + `code_presentation`.
- Aturan: kombinasi kunci ini harus unik. Periksa ini saat EDA.
- Jika ada duplikat, catat jumlahnya. Putuskan cara menanganinya bersama tim.

## 4. Penggantian istilah

| Istilah asli | Istilah umum |
|---|---|
| module | mata kuliah |
| presentation | periode kuliah |
| registration | pengambilan mata kuliah |
| VLE | platform belajar online |

- Penggantian nama dilakukan di tahap transform ETL.
- Nama kolom asli tetap disimpan sebagai kunci alami.
  - `code_module` menjadi `kode_mata_kuliah`.
  - `code_presentation` menjadi `kode_periode`.
- "Periode kuliah" adalah satu kali pembukaan mata kuliah. Kode seperti `2013J` berarti kuliah mulai Oktober 2013.
- Catat semua pemetaan nama di `docs/kamus_data.md`.
- Nama tabel final ditentukan oleh Arsitek DW.

## 5. Urutan kerja

1. Inventarisasi tabel (ukuran dan jumlah baris).
2. EDA tabel kecil.
3. Profiling ringan `studentVle` dengan DuckDB.
4. Periksa keunikan kunci grain.
5. Desain transformasi dan agregasi `studentVle`.
6. Uji agregasi pada sampel, lalu data penuh.
7. EDA hasil agregasi.
8. Implementasi extract dan transform di Pentaho.
9. Serah terima ke Arsitek DW dan peran data mining.
10. Dokumentasi, bukti penggunaan AI, persiapan demo.

## 6. Hal yang harus dicek saat EDA

- Apakah atribut demografi satu siswa sama di semua barisnya.
- Apakah ada ID di `studentVle` yang tidak ada di tabel registrasi.
- Berapa nilai kosong di `date_registration`, `date_unregistration`, dan nilai asesmen.
- Apakah ada siswa terdaftar tanpa data klik.
- Apakah ada duplikat pada kunci grain.

## 7. Keputusan yang masih terbuka

- Fakta mingguan (siswa × mata kuliah × periode kuliah × minggu): tunda sampai EDA selesai.
- Batas minggu untuk fitur prediksi.
- Cara menangani duplikat pada kunci grain, jika ada.
- Penerimaan pembagian data utama dan pendukung (bagian 2).