# 📊 Analisis Performa Penjualan E-Commerce

---

## 1. Business Question

Analisis ini bertujuan untuk menjawab beberapa pertanyaan berikut:

* Produk apa yang termasuk **underperformer** (harga tinggi tetapi penjualan rendah)?
* Apakah **budget iklan (Ad_Budget)** berpengaruh terhadap **Total_Sales**?
* Kategori produk mana yang paling **efisien** dalam penggunaan iklan?
* Siapa **pelanggan terbaik** berdasarkan analisis RFM?

---

## 2. Data Wrangling

Langkah-langkah pembersihan data yang dilakukan:

* Menghapus data yang tidak valid (misalnya harga ≤ 0)
* Mengubah kolom tanggal menjadi format `datetime`
* Memastikan tipe data sesuai (numerik untuk perhitungan)
* Membuat kolom baru:

  * `Total_Sales`
  * `Quantity`
  * `Price_Per_Unit`
* Mengecek dan menangani missing values

---

## 3. Insights

### 🔹 Korelasi Variabel (Heatmap)

* Terdapat hubungan antara **Quantity** dan **Total_Sales**
* **Ad_Budget** memiliki korelasi lemah terhadap penjualan

### 🔹 Produk Underperformer

* Produk dengan harga di atas rata-rata cenderung memiliki jumlah pembelian rendah
* Hal ini menunjukkan bahwa harga yang terlalu tinggi dapat menghambat penjualan

### 🔹 RFM Analysis

* Pelanggan dengan skor RFM tinggi merupakan pelanggan paling loyal
* Sebagian besar pelanggan memiliki frekuensi pembelian rendah

### 🔹 Efisiensi Kategori

* Beberapa kategori memiliki budget iklan tinggi tetapi tidak menghasilkan penjualan yang optimal
* Hal ini menunjukkan adanya inefisiensi dalam strategi pemasaran

### 🔹 Pengaruh Iklan

* Kelompok dengan budget iklan tinggi memiliki rata-rata penjualan lebih besar dibandingkan kelompok iklan rendah
* Menunjukkan bahwa iklan memiliki pengaruh terhadap peningkatan penjualan

---

## 4. Recommendation

Berdasarkan hasil analisis, berikut rekomendasi yang dapat diberikan:

* Menurunkan atau menyesuaikan harga produk yang termasuk underperformer
* Memberikan promo atau diskon untuk meningkatkan volume penjualan
* Fokus pada pelanggan dengan skor RFM tinggi (loyal customer)
* Mengoptimalkan penggunaan budget iklan pada kategori yang lebih efektif
* Mengevaluasi kategori dengan efisiensi rendah agar tidak terjadi pemborosan biaya

---

## 📌 Kesimpulan

Analisis menunjukkan bahwa harga, perilaku pelanggan, dan strategi iklan memiliki pengaruh terhadap performa penjualan. Dengan strategi yang tepat, perusahaan dapat meningkatkan efisiensi dan profitabilitas.
