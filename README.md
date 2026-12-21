# Eksplorasi Data Penjualan Bakery (Bakery Sales)

> Project Exploratory Data Analysis · KMTI21133  
> Program Studi Teknik Informatika  
> Sekolah Tinggi Teknologi Terpadu Nurul Fikri  
> Semester Ganjil 2026/2027

## 1. Deskripsi Proyek

Proyek ini merupakan kegiatan Exploratory Data Analysis (EDA)
terhadap dataset penjualan sebuah toko bakery di Prancis.

Analisis dilakukan untuk memahami karakteristik transaksi,
distribusi jumlah pembelian, hubungan antarvariabel, serta
pola penjualan berdasarkan waktu transaksi.

Proyek ini menggunakan Python melalui Google Colab dan
KNIME Analytics Platform untuk membandingkan hasil analisis
menggunakan pendekatan berbasis kode dan low-code.

## 2. Identitas Tim

| No | Nama | NIM |
|---|---|---|
| 1 | Alfandi Panca Saputra | 0110225026 |
| 2 | Muhammad Sultan Ridho | 0110225099 |
| 3 | Dzakwan Abdur Rasyid | 0110225036 |
| 4 | Mumtaaz Abdurrahman | 0110225164 |

### Pembagian Tugas Utama

| Nama | Tanggung Jawab |
|---|---|
| Alfandi Panca Saputra | Pemahaman dataset, pemeriksaan kualitas data, dan pembersihan data. |
| Muhammad Sultan Ridho | Analisis univariat, visualisasi distribusi, identifikasi outlier, serta perbandingan Python dan KNIME. |
| Dzakwan Abdur Rasyid | Analisis bivariat dan multivariat, korelasi, serta hubungan antarvariabel. |
| Mumtaaz Abdurrahman | Analisis lanjutan, regresi, analisis deret waktu, dan penyusunan hasil analisis. |

### Rencana Pembagian Peran per Milestone

Peran anggota direncanakan bergilir pada setiap milestone.

| Milestone | Koordinator | Data Engineer | Analis | Penulis / Visual Designer |
|---|---|---|---|---|
| M1 | Alfandi | Mumtaaz | Dzakwan | Sultan |
| M2 | Mumtaaz | Alfandi | Sultan | Dzakwan |
| M3 | Dzakwan | Mumtaaz | Sultan | Alfandi |
| M4 | Sultan | Dzakwan | Alfandi | Mumtaaz |
| M5 | Alfandi | Sultan | Mumtaaz | Dzakwan |

### Tanggung Jawab Setiap Peran

- **Koordinator:** Mengatur jadwal, memantau perkembangan proyek, dan mengoordinasikan pengumpulan tugas.
- **Data Engineer:** Mengelola dataset, melakukan pembersihan, serta menjaga keutuhan data mentah.
- **Analis:** Melakukan analisis statistik, memilih metode, dan menginterpretasikan hasil.
- **Penulis / Visual Designer:** Menyusun dokumentasi, laporan, visualisasi, dan bahan presentasi.

## 3. Latar Belakang

Data transaksi penjualan dapat digunakan untuk memahami
aktivitas bisnis dan pola pembelian pelanggan.

Dalam kegiatan operasional toko bakery, informasi mengenai
produk yang sering dibeli, jumlah pembelian, serta waktu
terjadinya transaksi dapat membantu pengelola toko dalam
merencanakan persediaan dan pelayanan.

Melalui proyek ini, tim melakukan eksplorasi terhadap dataset
Bakery Sales untuk memperoleh informasi berdasarkan data
transaksi yang tersedia.

## 4. Tujuan Analisis

1. Mengetahui karakteristik dan kualitas dataset penjualan bakery.
2. Mengidentifikasi dan menangani permasalahan kualitas data.
3. Mengetahui distribusi jumlah pembelian dan total pembayaran.
4. Mengidentifikasi produk yang paling sering tercatat.
5. Menganalisis hubungan jumlah pembelian dengan nilai transaksi.
6. Mengetahui pola penjualan berdasarkan waktu.
7. Membandingkan hasil analisis Python dan KNIME.

## 5. Pertanyaan Analisis

1. Produk apa yang paling sering muncul dalam catatan penjualan positif?
2. Bagaimana hubungan antara jumlah unit yang dibeli dengan nilai belanja per struk?
3. Apakah proporsi transaksi sebelum pukul 12.00 berbeda antara hari kerja dan akhir pekan?
4. Bulan mana yang mencatat nilai penjualan tertinggi dan apakah peringkatnya berubah apabila dihitung berdasarkan rata-rata penjualan per hari tercatat?

## 6. Sumber dan Deskripsi Dataset

| Keterangan | Informasi |
|---|---|
| Nama dataset | French Bakery Daily Sales |
| Sumber | Kaggle |
| Pembuat dataset | Matthieu Gimbert |
| Format | CSV |
| Lokasi | Prancis |
| Periode | 2 Januari 2021 – 30 September 2022 |
| Jumlah baris mentah | 234.005 |
| Jumlah kolom mentah | 7 termasuk indeks tambahan |
| Jumlah baris bersih | 231.511 |
| Jumlah kolom bersih | 9 |
| Jumlah tiket setelah cleaning | 135.686 |
| Keterangan hak cipta | Data files © Original Authors |

**Link dataset:**

[French Bakery Daily Sales – Kaggle](https://www.kaggle.com/datasets/matthieugimbert/french-bakery-daily-sales)

**Sitasi:**

Gimbert, M. (tanpa tahun). *French Bakery Daily Sales*
[Dataset]. Kaggle.

Keterangan hak cipta yang tercantum pada sumber belum
memastikan izin distribusi ulang dataset. Penggunaan dan
distribusi data mengikuti ketentuan pemilik dataset.

### Satuan Observasi

Setiap baris merepresentasikan satu catatan produk dalam
suatu transaksi. Satu nomor transaksi dapat memiliki beberapa
baris produk yang berbeda.

### Variabel Dataset

| Nama Kolom | Tipe Data | Keterangan |
|---|---|---|
| date | Tanggal | Tanggal transaksi |
| time | Waktu | Waktu transaksi |
| ticket_number | Identifikasi | Nomor transaksi |
| article | Kategorikal | Nama produk bakery |
| Quantity | Numerik | Jumlah unit produk |
| unit_price | Numerik | Harga satuan dalam euro |
| datetime | Datetime | Gabungan tanggal dan waktu transaksi |
| total_bayar | Numerik | Hasil perkalian Quantity dan unit_price per baris |
| bulan | Kategorikal | Periode tahun dan bulan transaksi |

Informasi lebih lengkap tersedia pada
[data_dictionary.md](data_dictionary.md).

## 7. Privasi dan Penanganan Data Pribadi

Dataset tidak memuat identitas langsung pelanggan seperti
nama, alamat, nomor telepon, maupun alamat email.

| Variabel | Kategori | Penanganan |
|---|---|---|
| Unnamed: 0 | Nonpribadi | Dihapus dari data olahan |
| date | Pengenal tidak langsung | Digunakan dalam analisis agregat |
| time | Pengenal tidak langsung | Dikelompokkan berdasarkan waktu transaksi |
| ticket_number | Pengenal tidak langsung | Dikodekan ulang menjadi nomor berurutan |
| article | Nonpribadi | Dipertahankan untuk analisis produk |
| Quantity | Nonpribadi | Diperiksa validitasnya |
| unit_price | Nonpribadi | Dikonversi menjadi numerik |

Data mentah dipertahankan dalam kondisi asli.
Seluruh proses perubahan dilakukan pada salinan data
melalui notebook Python.

## 8. Struktur Repositori

```text
Praktikum_EDA/
├── data/
│   ├── raw/
│   │   └── Bakery sales.csv
│   └── processed/
│       └── bakery_bersih.csv
│
├── notebooks/
│   ├── 01_quality.ipynb
│   ├── 02_cleaning.ipynb
│   ├── 03_univariate.ipynb
│   ├── 04_multivariate.ipynb
│   └── 05_advanced.ipynb
│
├── knime/
│   └── EDA_Bakery_Sales_M4..knwf
│
├── reports/
│   ├── figures/
│   ├── Laporan.md
│   ├── data_quality_report.docx
│   ├── acuan_python_M4.csv
│   └── bulanan.csv
│
├── README.md
├── requirements.txt
├── data_dictionary.md
├── cleaning_log.md
├── ai_usage_log.md
├── cek_m2.py
└── .gitignore
```

Folder `data/raw/` digunakan untuk menyimpan dataset asli
secara lokal apabila tidak tersedia dalam hasil unduhan
repositori.

## 9. Tahapan Pengerjaan Proyek

| Milestone | Pertemuan | Kegiatan |
|---|---|---|
| M1 | 1–3 | Proposal, akuisisi data, perumusan pertanyaan analisis, dan kamus data |
| M2 | 4–5 | Pemeriksaan kualitas dan pembersihan data |
| M3 | 6–8 | Analisis univariat, bivariat, dan multivariat |
| M4 | 9–11 | Implementasi workflow KNIME dan perbandingan dengan Python |
| M5 | 12–16 | Analisis lanjutan, penyusunan laporan, dan presentasi akhir |

## 10. Proses Pembersihan Data

Pemeriksaan kualitas data dilakukan berdasarkan lima dimensi.

- Completeness (kelengkapan)
- Uniqueness (keunikan)
- Consistency (konsistensi)
- Validity (validitas)
- Accuracy (akurasi)

### Tahapan Pembersihan

1. Menghapus kolom indeks tambahan `Unnamed: 0`.
2. Mengubah format `unit_price` menjadi numerik.
3. Mengeluarkan baris dengan Quantity kurang dari atau sama dengan nol.
4. Menghapus pengulangan baris yang identik.
5. Membuat variabel turunan datetime, total_bayar, dan bulan.
6. Melakukan pengodean ulang nomor transaksi.
7. Melakukan validasi akhir terhadap dataset.

### Hasil Pembersihan

| Keterangan | Jumlah |
|---|---:|
| Data mentah | 234.005 |
| Quantity tidak positif yang dikeluarkan | 1.295 |
| Baris duplikat yang dihapus | 1.199 |
| Data bersih | 231.511 |
| Missing values setelah cleaning | 0 |
| Duplikat setelah cleaning | 0 |

Nilai harga nol tetap dipertahankan karena informasi yang
tersedia belum cukup untuk memastikan bahwa nilai tersebut
merupakan kesalahan pencatatan.

Outlier juga dipertahankan selama tidak ditemukan bukti
bahwa nilai tersebut merupakan kesalahan data.

Dokumentasi keputusan pembersihan tersedia pada
[cleaning_log.md](cleaning_log.md).

## 11. Tools dan Teknologi

| Tools | Kegunaan |
|---|---|
| Python | Pengolahan dan analisis data |
| Google Colab | Menjalankan notebook |
| JupyterLab | Menjalankan notebook secara lokal |
| Pandas | Manipulasi dan pengolahan data |
| NumPy | Perhitungan numerik |
| Matplotlib | Visualisasi data |
| SciPy | Analisis statistik |
| KNIME Analytics Platform | Analisis berbasis low-code |
| GitHub | Pengelolaan versi dan kolaborasi tim |

Daftar pustaka Python beserta versinya tersedia pada
[requirements.txt](requirements.txt).

## 12. Cara Menjalankan Proyek

### A. Mengunduh Repositori

Gunakan branch `bakerySales-Proyek-eda`.

```bash
git clone -b bakerySales-Proyek-eda --single-branch https://github.com/msultanridhoridho-alt/Praktikum_EDA.git
cd Praktikum_EDA
```

Repositori juga dapat diunduh melalui fitur Download ZIP
pada GitHub dengan memilih branch proyek terlebih dahulu.

Pastikan dataset asli tersedia pada lokasi berikut.

```text
data/raw/Bakery sales.csv
```

### B. Menjalankan melalui Google Colab

1. Ekstrak repositori lengkap. Simpan folder proyek di Google Drive dengan nama `MyDrive/EDA/Bakery-Sales-EDA`. Pastikan folder ini langsung berisi `data` dan `notebooks`.
2. Buka notebook di Colab. Di panel **Files**, pilih **Mount Drive** dan izinkan akses. Ulangi saat memakai runtime baru.
3. Dari direktori kerja bawaan Colab, jalankan notebook 01 sampai 05 secara berurutan. Notebook 02 menghasilkan `data/processed/bakery_bersih.csv` untuk notebook 03–05.

Notebook mencari folder `data` dari direktori kerja, lalu dari induknya jika berada di `notebooks`. Jika belum ditemukan, notebook memeriksa `drive/MyDrive/EDA/Bakery-Sales-EDA` relatif terhadap direktori kerja. Di JupyterLab lokal, Google Drive tidak diperlukan.

### C. Menjalankan melalui JupyterLab

Gunakan Python 3.12 dan buka terminal pada folder utama proyek.

Buat virtual environment.

```bash
python -m venv .venv
```

Aktifkan virtual environment pada Windows PowerShell.

```powershell
.\.venv\Scripts\Activate.ps1
```

Pasang pustaka yang diperlukan.

```bash
python -m pip install -r requirements.txt
```

Jalankan JupyterLab.

```bash
python -m jupyterlab
```

### D. Urutan Menjalankan Notebook

| Urutan | Notebook | Fungsi |
|---|---|---|
| 1 | [01_quality.ipynb](notebooks/01_quality.ipynb) | Pemeriksaan kualitas dataset |
| 2 | [02_cleaning.ipynb](notebooks/02_cleaning.ipynb) | Pembersihan dan validasi data |
| 3 | [03_univariate.ipynb](notebooks/03_univariate.ipynb) | Analisis distribusi dan outlier |
| 4 | [04_multivariate.ipynb](notebooks/04_multivariate.ipynb) | Analisis hubungan antarvariabel |
| 5 | [05_advanced.ipynb](notebooks/05_advanced.ipynb) | Analisis lanjutan dan tren waktu |

Jalankan seluruh sel pada masing-masing notebook dari awal
hingga akhir menggunakan Run All.

Notebook `02_cleaning.ipynb` menghasilkan dataset bersih
yang digunakan oleh notebook berikutnya.

```text
data/processed/bakery_bersih.csv
```

### E. Menjalankan Workflow KNIME

1. Buka KNIME Analytics Platform.
2. Pilih menu Import Workflow.
3. Pilih file workflow yang tersedia pada folder `knime/`.
4. Buka workflow hasil impor.
5. Pastikan CSV Reader membaca dataset yang disertakan dalam workflow.
6. Jalankan seluruh node menggunakan Execute All.
7. Periksa hasil statistik, visualisasi, dan korelasi.
8. Buka output Math Formula untuk melihat hasil perbandingan.

Workflow tersedia pada
[EDA_Bakery_Sales_M4..knwf](knime/EDA_Bakery_Sales_M4..knwf).

Dataset yang disertakan dalam workflow memiliki 231.511
baris dan 8 kolom. Kolom datetime tidak disertakan karena
tidak digunakan dalam perbandingan statistik M4.

### F. Pemeriksaan Kelengkapan M2

Jalankan perintah berikut dari folder utama proyek.

```bash
python cek_m2.py
```

Skrip ini digunakan untuk memeriksa kelengkapan berkas M2.
Penilaian kualitas analisis tetap mengacu pada rubrik dosen.

## 13. Ringkasan Hasil Analisis

### Analisis Univariat

| Besaran | Hasil |
|---|---:|
| Rata-rata Quantity | 1,559 |
| Median Quantity | 1 |
| Maksimum Quantity | 200 |
| Rata-rata total_bayar | €2,427 |
| Median total_bayar | €1,60 |
| Produk paling sering tercatat | Traditional Baguette |

Distribusi Quantity dan total_bayar cenderung condong
ke kanan. Median digunakan untuk menggambarkan kondisi
pembelian yang umum karena terdapat sejumlah pembelian
dengan nilai ekstrem.

### Analisis Bivariat dan Multivariat

Analisis dilakukan menggunakan beberapa metode.

- Korelasi Pearson dan Spearman.
- Scatter plot.
- Heatmap korelasi.
- Crosstab.
- Cramér's V.
- Faceting.

Hasil analisis menunjukkan adanya hubungan positif antara
jumlah unit dan nilai belanja per struk.

Proporsi transaksi sebelum pukul 12.00 juga lebih tinggi
pada akhir pekan dibandingkan hari kerja.

Hubungan statistik yang ditemukan tidak digunakan untuk
menyimpulkan hubungan sebab-akibat.

### Analisis Lanjutan

Analisis lanjutan dilakukan untuk memahami hubungan
antarvariabel dan pola penjualan berdasarkan waktu.

Agustus 2022 mencatat nilai penjualan tertinggi sebesar
€53.958,90 dengan rata-rata €1.740,61 per hari tercatat.

Data yang tersedia mencakup 600 hari dengan catatan
transaksi dari 637 hari kalender selama periode pengamatan.

## 14. Perbandingan Python dan KNIME

Perbandingan dilakukan menggunakan tiga variabel numerik,
yaitu Quantity, unit_price, dan total_bayar.

| Besaran | Python | KNIME |
|---|---:|---:|
| Mean Quantity | 1,559 | 1,559 |
| Mean unit_price | 1,664 | 1,664 |
| Mean total_bayar | 2,427 | 2,427 |
| Standar deviasi Quantity | 1,200 | 1,200 |
| Standar deviasi unit_price | 1,717 | 1,717 |
| Standar deviasi total_bayar | 2,567 | 2,567 |
| Pearson Quantity × unit_price | -0,082 | -0,082 |
| Pearson Quantity × total_bayar | 0,528 | 0,528 |
| Pearson unit_price × total_bayar | 0,725 | 0,725 |
| Spearman Quantity × unit_price | -0,056 | -0,056 |
| Spearman Quantity × total_bayar | 0,599 | 0,599 |
| Spearman unit_price × total_bayar | 0,702 | 0,702 |

Berdasarkan hasil perbandingan, kedua alat menghasilkan
nilai yang konsisten hingga tiga angka desimal.

Perbandingan ini menggunakan data pada tingkat baris
produk. Analisis hubungan pada tingkat struk dilakukan
secara terpisah dalam notebook multivariat.

Nilai acuan Python tersedia pada
[acuan_python_M4.csv](reports/acuan_python_M4.csv).

## 15. Keterbatasan Analisis

- Dataset hanya berasal dari satu toko bakery.
- Identitas pelanggan tidak tersedia sehingga loyalitas pelanggan tidak dapat dianalisis.
- Data biaya produksi tidak tersedia sehingga laba bersih tidak dapat dihitung.
- Informasi stok dan jam operasional toko tidak tersedia.
- Baris dengan Quantity tidak positif dikeluarkan dari analisis penjualan positif.
- Hari tanpa catatan transaksi tidak otomatis dianggap sebagai hari dengan penjualan nol.
- Penghapusan baris identik berpotensi menghilangkan pembelian berulang yang sah.

## 16. Dokumentasi Proyek

| Dokumentasi | Lokasi |
|---|---|
| Kamus data | [data_dictionary.md](data_dictionary.md) |
| Catatan pembersihan | [cleaning_log.md](cleaning_log.md) |
| Catatan penggunaan AI | [ai_usage_log.md](ai_usage_log.md) |
| Laporan kualitas data | [Data Quality Report](reports/data_quality_report.docx) |
| Laporan analisis | [Laporan.md](reports/Laporan.md) |
| Visualisasi | [reports/figures](reports/figures/) |
| Workflow KNIME | [knime](knime/) |
| Dependensi Python | [requirements.txt](requirements.txt) |

## 17. Kesimpulan

Berdasarkan hasil eksplorasi data, Traditional Baguette
merupakan produk yang paling sering tercatat dalam
dataset penjualan bakery.

Jumlah pembelian dan nilai transaksi memiliki hubungan
positif. Pola transaksi juga menunjukkan perbedaan
berdasarkan waktu dan jenis hari.

Hasil perbandingan Python dan KNIME menunjukkan konsistensi
pada statistik deskriptif serta korelasi yang diperiksa.

Hasil analisis dapat digunakan sebagai bahan pertimbangan
dalam memahami pola penjualan dan merencanakan persediaan
produk.

---

**Tim Bakery Sales**  
Teknik Informatika  
STT Terpadu Nurul Fikri  
Semester Ganjil 2026/2027
