# Perbandingan SARIMA dan Random Forest untuk Peramalan Volume Panen Mingguan Pasar Tani Surabaya

Proyek akhir mata kuliah **Analisis Deret Waktu** (Program Studi Sains Data, UPN "Veteran" Jawa Timur).
Proyek ini membandingkan model statistik **SARIMA** dengan model pembelajaran mesin **Random Forest** untuk meramalkan volume panen mingguan dari jadwal tanam-panen Pasar Tani Surabaya, dengan **naif musiman** sebagai tolok ukur.

**Penulis:** Carissa Naura Rajwa (24083010063)
**Mata kuliah:** Analisis Deret Waktu | **Dosen:** [isi nama dosen]

---

## Tujuan

Membandingkan ketepatan SARIMA, Random Forest, dan naif musiman pada periode uji yang sama, memakai MAE, RMSE, dan MASE.

## Data

| Aspek | Keterangan |
|---|---|
| Sumber | Dokumen *Rancangan Keberlanjutan Rantai Pasok Pasar Tani*, sheet `4_Jadwal_Tanam_Panen` |
| Sifat data | **Jadwal rencana** tanam-panen, bukan hasil panen aktual |
| Deret yang dibentuk | Volume target panen (kg) dari batch yang mulai panen, dijumlahkan per minggu |
| Rentang | 30 Agustus 2026 sampai 30 Januari 2028 |
| Frekuensi dan jumlah | Mingguan, 75 pengamatan |
| Satuan | Kilogram |
| Baris dipakai | 690 dari 1.059 baris (hanya yang bersatuan kg) |

**Penyiapan data.** Data diperiksa dari duplikat (0), nilai kosong (hanya kolom jumlah bibit yang kosong dan tidak dipakai sebagai target), dan konsistensi tanggal (semua valid). Baris bersatuan selain kilogram (ekor, butir, ikat, dan lain-lain) tidak diikutkan agar angkanya sebanding.

**Karakteristik.** Volume naik, mendatar, lalu turun, dan berpola dua mingguan. Uji ADF pada data penuh menghasilkan p = 0,9121, sehingga data tidak stasioner.

## Metode

1. **Pembagian data berurutan:** 60 minggu latih (30 Agustus 2026 sampai 17 Oktober 2027) dan 15 minggu uji (24 Oktober 2027 sampai 30 Januari 2028). Tidak ada pengacakan.
2. **SARIMA:** diferensiasi biasa dan musiman (d = 1, D = 1, s = 2) membuat data latih stasioner (ADF p < 0,001). Orde dipilih dengan AIC dari 36 kandidat, menghasilkan **SARIMA(0,1,1)(1,1,1)₂**. Residual lolos uji Ljung-Box (p = 0,797).
3. **Random Forest:** fitur lag 1 dan 2, fase minggu (genap/ganjil), serta jumlah batch ditanam dalam 12 dan 26 minggu terakhir (dari jadwal tanam). Hyperparameter disetel dengan validasi berurutan pada data latih: 500 pohon, kedalaman maksimum 5, minimum daun 1.
4. **Naif musiman:** mengulang volume dua minggu terakhir data latih.
5. **Strategi prediksi:** ketiga model meramalkan 15 minggu sekaligus dari akhir data latih (rekursif untuk Random Forest). Prediksi dipotong di nol karena volume panen tidak bernilai negatif.
6. **Evaluasi:** MAE, RMSE, dan MASE pada data uji. Penyebut MASE adalah rata-rata galat naif musiman pada data latih.

## Hasil

| Model | MAE (kg) | RMSE (kg) | MASE |
|---|---|---|---|
| Naif musiman | 877,20 | 1.163,01 | 4,17 |
| **SARIMA** | **745,83** | **979,45** | **3,55** |
| Random Forest | 938,25 | 1.069,87 | 4,46 |

- SARIMA menghasilkan kesalahan terkecil pada ketiga metrik. Random Forest hanya mengungguli naif musiman pada RMSE.
- Semua model mengikuti aktual pada beberapa minggu pertama uji, tetapi gagal meramalkan penurunan volume panen ke nol sejak pertengahan November 2027. Penurunan itu kemungkinan tidak muncul di data latih.
- MASE di atas 1 pada semua model menunjukkan ramalan 15 minggu lebih sulit daripada ramalan satu langkah pada data latih.

## Keterbatasan

- Data berupa jadwal rencana, bukan panen aktual.
- Hanya satu periode uji, dan periodenya jatuh di fase penurunan volume panen.
- Random Forest memakai jadwal tanam sebagai fitur, sedangkan SARIMA hanya memakai riwayat panen, sehingga informasinya tidak setara.
- Satuan target panen tidak seragam, dan beberapa komoditas bernilai besar mendominasi total mingguan.
- Hasil ini tidak berlaku umum untuk deret waktu lain.

## Penelitian selanjutnya

- Menerapkan validasi bergulir pada beberapa periode uji.
- Memakai data panen aktual dari lapangan.
- Membandingkan SARIMAX dengan jadwal tanam sebagai peubah penjelas agar informasi kedua model setara.

## Cara menjalankan

1. Salin repositori ini, atau unggah notebook dan data ke Google Colab.
2. Pastikan file Excel ada di folder yang sama dengan notebook, dan sesuaikan variabel `FILE` di sel pengaturan.
3. Jalankan seluruh sel `Notebook_Peramalan_Panen_SARIMA_RandomForest.ipynb` secara berurutan.
4. Untuk menjalankan di komputer sendiri: `pip install -r requirements.txt`.

Notebook menghasilkan `tabel_evaluasi.csv`, `tabel_galat_fase.csv`, `prediksi_uji.csv`, serta gambar `poster_data.png`, `poster_hasil.png`, dan `poster_galat.png`.

## Struktur repositori

```
.
├── Notebook_Peramalan_Panen_SARIMA_RandomForest.ipynb   # seluruh analisis, langkah 0 sampai 6
├── Rancangan_Keberlanjutan_Rantai_Pasok_Pasar_Tani.xlsx # data (lihat catatan di bawah)
├── requirements.txt
├── poster.pdf                                           # poster A1 (opsional)
└── README.md
```

> Catatan: pastikan data boleh dibagikan sebelum diunggah. Jika tidak, hapus berkas Excel dan jelaskan cara memperolehnya.

## Referensi

- Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32. https://doi.org/10.1023/A:1010933404324
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (edisi ke-3). OTexts. https://otexts.com/fpp3/
- Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting, 22*(4), 679–688. https://doi.org/10.1016/j.ijforecast.2006.03.001
