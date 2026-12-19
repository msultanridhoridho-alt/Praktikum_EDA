# Cleaning Log

**Tim:** Bakery Sales  
**Dataset:** French Bakery Daily Sales  
**Baris mentah:** 234.005 → **baris bersih:** 231.511  
**Terakhir diperbarui:** 19 Desember 2026

## Urutan langkah

| # | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---|---|---|---:|---|---|
| 1 | Hapus kolom indeks | `Unnamed: 0` | 234.005 | Hapus kolom | Nomor urut ekspor membuat baris yang isinya sama terlihat berbeda. |
| 2 | Perbaiki tipe data | `unit_price` | 234.005 | Hapus simbol euro dan ubah koma desimal menjadi titik | Harga harus berupa angka agar nilai penjualan dapat dihitung. |
| 3 | Saring kuantitas | `Quantity` | 1.295 | Keluarkan baris dengan kuantitas nol atau negatif | Analisis berfokus pada penjualan positif. Penyaringan dilakukan lebih dahulu agar koreksi yang berulang tidak dihitung lagi sebagai duplikat penjualan. |
| 4 | Tangani duplikat | Seluruh kolom selain indeks | 1.199 | Simpan kemunculan pertama | Baris yang sama pada tiket, waktu, produk, jumlah, dan harga yang sama berpotensi dihitung dua kali. |
| 5 | Buat kolom turunan | `datetime`, `total_bayar` | 231.511 | Gabungkan tanggal dan waktu serta kalikan kuantitas dengan harga satuan | Analisis memerlukan waktu transaksi dan nilai setiap baris produk. |
| 6 | Periksa nilai kosong | Seluruh kolom | 0 | Tanpa imputasi | Semua kolom terisi setelah konversi. |
| 7 | Kodekan nomor tiket | `ticket_number` | 231.511 | Ganti dengan kode berurutan | Kode mempertahankan hubungan antarbaris dalam satu tiket tanpa menampilkan nomor aslinya. |
| 8 | Bentuk periode dan sesuaikan tipe data | `bulan`, `Quantity` | 231.511 | Gunakan format tahun-bulan dan kuantitas bilangan bulat | Periode membedakan bulan yang sama pada tahun berbeda. Seluruh kuantitas berupa unit utuh. |

### Alternatif yang ditolak

Mengubah kuantitas negatif menjadi positif dengan nilai absolut ditolak karena kemungkinan retur atau koreksi akan ikut dihitung sebagai penjualan. Semua 1.295 baris yang disaring bernilai negatif. Tidak ada kuantitas nol.

Mempertahankan seluruh pengulangan akan menaikkan nilai penjualan positif dari €561.795,55 menjadi €562.716,70. Kami menyimpan satu kemunculan agar risiko hitung ganda berkurang. Jika pengulangan itu sah, nilai penjualan dapat terhitung terlalu rendah hingga €921,15.

## Peta keputusan manual

| Nilai asal | Diubah menjadi | Dasar keputusan |
|---|---|---|
| — | — | Tidak ada kategori yang digabungkan secara manual karena tidak tersedia acuan kesetaraan produk. |

## Yang sengaja TIDAK diubah

| Masalah | Mengapa dibiarkan | Akibat bagi analisis |
|---|---|---|
| 5 baris dengan nama produk `.` | Nama produk asli tidak diketahui. | Baris tetap masuk dalam total penjualan dan dikecualikan dari peringkat produk. |
| 31 baris dengan harga nol | Harga sebenarnya tidak dapat dipastikan. | Unit tetap dihitung dengan nilai penjualan €0. |
| Produk dengan ukuran atau porsi berbeda | Ukuran membedakan varian produk. | Frekuensi tiap varian dihitung terpisah. |
| Kuantitas hingga 200 unit | Tidak ada bukti kesalahan input. | Nilai ekstrem dapat menaikkan rata-rata sehingga median digunakan untuk menggambarkan pembelian umum. |

## Pertanyaan yang belum terjawab

- [ ] Apakah kuantitas negatif menunjukkan retur, pembatalan, atau koreksi kasir?
- [ ] Apakah baris identik dalam satu tiket merupakan pembelian terpisah?
- [ ] Apa arti harga nol dan label produk `.` dalam sistem kasir?

## Dampak keseluruhan

| Ukuran | Sebelum | Sesudah | Catatan |
|---|---:|---:|---|
| Jumlah baris | 234.005 | 231.511 | 1.295 baris nonpositif dan 1.199 pengulangan dihapus. |
| Jumlah kolom | 7 | 9 | Satu kolom indeks dihapus dan tiga kolom turunan ditambahkan. |
| Total sel kosong | 0 | 0 | Label titik dan harga nol dipertahankan. |
| Baris duplikat | 1.210 | 0 | Pemeriksaan mengabaikan indeks ekspor. Sebanyak 11 pengulangan sudah tersaring pada langkah 3. |
| Kategori pada kolom article | 149 | 149 | Termasuk label titik yang belum teridentifikasi. |

## Reproduktibilitas

- [x] Sel kode notebook 01 dan 02 diuji dari awal dalam sesi Python terpisah pada 19 Desember 2026.
- [x] Pembersihan dibungkus dalam satu fungsi.
- [x] Data mentah tidak berubah dan data/raw/ masuk .gitignore.
- [ ] Pastikan CSV mentah tidak dilacak Git sebelum mengunggah.
- [x] Hasil tersimpan di `data/processed/`.
- [x] Paket lokal lulus `python cek_m2.py` pada 19 Desember 2026. Ulangi setelah perubahan.
