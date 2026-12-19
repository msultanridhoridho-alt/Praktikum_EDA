# Kamus Data

Sumber data : [Kaggle – French Bakery Daily Sales](https://www.kaggle.com/datasets/matthieugimbert/french-bakery-daily-sales)  
Lisensi     : Data files © Original Authors  
Berkas      : `data/raw/Bakery sales.csv`  
Jumlah baris: 234.005 · Jumlah kolom: 7  
Diunduh     : —

## Daftar variabel

| Nama kolom | Tipe | Satuan | Deskripsi | Nilai yang mungkin | Data pribadi? | Sumber |
|---|---|---|---|---|---|---|
| Unnamed: 0 | Bilangan bulat | Indeks | Nomor baris ekspor | Bilangan nonnegatif | Tidak | CSV mentah |
| date | Tanggal | YYYY-MM-DD | Tanggal transaksi | 2021-01-02 hingga 2022-09-30 | Tidak langsung | CSV mentah |
| time | Waktu | HH:MM | Waktu transaksi | Jam dan menit | Tidak langsung | CSV mentah |
| ticket_number | Identifikasi nominal | Tiket | Kode transaksi | Satu kode per tiket | Tidak langsung | CSV mentah |
| article | Kategorikal | Produk | Nama produk | 149 label termasuk titik | Tidak | CSV mentah |
| Quantity | Bilangan bulat | Unit | Jumlah produk per baris | −200 hingga 200 sebelum pembersihan | Tidak | CSV mentah |
| unit_price | Desimal | Euro per unit | Harga satuan | Nol atau positif | Tidak | CSV mentah |
| datetime | Tanggal dan waktu | Menit | Waktu transaksi | Tanggal dan jam dalam periode data | Tidak langsung | date dan time |
| total_bayar | Desimal | Euro | Nilai per baris | 0 hingga 200 setelah pembersihan | Tidak | Quantity × unit_price |
| bulan | Periode | YYYY-MM | Bulan transaksi | 2021-01 hingga 2022-09 | Tidak | datetime |

## Tindakan penanganan data pribadi

| Kolom | Kategori | Tindakan | Alasan |
|---|---|---|---|
| ticket_number | Tidak langsung | Dikodekan ulang | Mengelompokkan produk dalam satu transaksi tanpa menampilkan nomor tiket asli. |
| date, time, datetime | Tidak langsung | Diringkas per periode dalam laporan | Mengurangi kemungkinan pencocokan dengan struk tertentu. |

## Catatan tambahan

Label `.` menunjukkan produk yang tidak teridentifikasi. Satu tiket dapat memuat beberapa baris produk.
