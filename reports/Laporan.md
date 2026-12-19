# Pola pembelian bakery di Prancis

**KMTI21133 · Teknik Informatika STT Terpadu Nurul Fikri · Ganjil 2026/2027**

Alfandi Panca Saputra (0110225026), Muhammad Sultan Ridho (0110225099), Dzakwan Abdur Rasyid (0110225036) dan Mumtaaz Abdurrahman (0110225164).

## Ringkasan

Pada 2 Januari 2021 hingga 30 September 2022, satu toko bakery mencatat 135.686 tiket dengan nilai penjualan positif €561.795,55 setelah pembersihan. Traditional Baguette muncul pada 29,06% baris produk. Agustus 2021 memiliki baris produk terbanyak, sedangkan Agustus 2022 mencatat nilai penjualan tertinggi. Untuk merencanakan stok, toko perlu memeriksa jumlah unit per produk di samping frekuensi kemunculannya.

## Data dan metode

Kami menggunakan [French Bakery Daily Sales](https://www.kaggle.com/datasets/matthieugimbert/french-bakery-daily-sales). Setiap baris mencatat satu entri produk. Beberapa entri dapat memiliki nomor tiket yang sama. Setelah mengabaikan indeks ekspor, kami mengonversi harga dan waktu serta memeriksa konsistensi jam tiap tiket.

Dari 234.005 baris awal, kami menyisihkan 1.295 baris dengan kuantitas nonpositif dan 1.199 pengulangan identik di antara baris positif. Hasilnya 231.511 baris. Jika semua pengulangan merupakan pembelian yang sah, keputusan ini mengurangi nilai tercatat sebesar €921,15. Kami mempertahankan harga nol dan mengecualikan lima label titik dari peringkat produk. [Catatan pembersihan](../cleaning_log.md) memuat rincian keputusan.

## 1. Produk apa yang paling sering muncul?

Traditional Baguette muncul 67.266 kali, disusul Coupe 19.537 kali dan Baguette 15.214 kali. Satu baris bisa mewakili beberapa unit. Peringkat ini menjawab frekuensi pencatatan, bukan volume barang terjual.

![Sepuluh label produk teratas](figures/produk.png)

Median kuantitas per baris adalah 1 unit dan median nilainya €1,60. Sejumlah kecil pembelian besar menarik rata-rata hingga 1,56 unit dan €2,43. Kami mempertahankan nilai ekstrem karena tidak ada bukti yang cukup untuk menganggapnya salah.

## 2. Bagaimana jumlah unit berkaitan dengan nilai tiket?

Kami menjumlahkan unit dan nilai per tiket. Korelasi Spearman 0,815 dan Pearson 0,725 menunjukkan hubungan positif. Spearman merangkum urutan nilai dengan pengaruh yang lebih kecil dari besarnya nilai ekstrem. Hubungan ini sebagian berasal dari rumus nilai penjualan yang memuat kuantitas. Harga dan kombinasi produk juga menentukan nilai tiket.

![Hubungan unit dan nilai menurut jenis hari](figures/kelompok.png)

Hubungan tetap positif pada akhir pekan (Spearman 0,867) dan hari kerja (0,783). Median nilai tiket masing-masing €2,85 dan €2,45. Perbedaan itu tidak membuktikan bahwa akhir pekan menyebabkan pelanggan membelanjakan lebih banyak uang.

## 3. Kapan penjualan terkonsentrasi?

Pada akhir pekan, 74,85% tiket tercatat sebelum siang, dibandingkan 61,07% pada hari kerja. Hubungan jenis hari dan sesi waktu tergolong lemah (V Cramér 0,138). Sebelum mengubah jadwal karyawan, toko perlu memeriksa jumlah tiket per jam buka karena durasi operasional tidak tersedia.

Agustus 2021 mencatat 20.138 baris produk dan nilai €48.713,20. Pada Agustus 2022 nilai mencapai €53.958,90. Keduanya memiliki 31 hari teramati, sehingga selisih tersebut tidak berasal dari jumlah hari yang tercatat. Belum ada cukup tahun untuk memastikan pola musiman.

![Deret harian dan rata-rata bergerak](figures/harian.png)

Sebanyak 37 dari 637 hari kalender tidak memiliki catatan. Rata-rata bergerak hanya dihitung pada tujuh hari berturut-turut dengan data lengkap. Tanggal 14 Agustus 2022 memiliki nilai harian tertinggi, €3.177. Data tidak menunjukkan apakah hari yang kosong merupakan hari libur atau kehilangan catatan.

## Batas pemeriksaan dan tindak lanjut

Analisis ini mengukur penjualan positif pada satu toko. Data tidak mencakup biaya dan tidak dapat digunakan untuk menghitung laba.
