# UAS Machine Learning
## Implementasi K-Means, PCA, dan Q-Learning

Repositori ini berisi pengerjaan Ujian Akhir Semester (UAS) mata kuliah **Machine Learning**. Tugas mencakup penerapan algoritma clustering, reduksi dimensi, dan reinforcement learning menggunakan dataset serta environment yang telah disediakan.

## Identitas Mahasiswa

| Keterangan | Data |
|---|---|
| Nama | Adi Setiyawan |
| NIM | 241011400584 |
| Kelas | Reg B |
| Mata Kuliah | Machine Learning |
| Random State | 84 |

## Struktur Repositori

Pastikan seluruh file berikut tersedia di dalam repositori:

```text
uas-machine-learning-241011400584/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Teknologi dan Library

Pengerjaan menggunakan Python dengan library:

- **NumPy** — implementasi perhitungan, StandardScaler, K-Means, PCA, GridWorld, dan Q-Learning.
- **Pandas** — membaca dataset, mengolah data, serta membuat tabel hasil.
- **Matplotlib** — visualisasi data, cluster, grafik evaluasi, dan labirin.
- **scikit-learn** — hanya digunakan pada bagian bonus untuk membandingkan hasil implementasi mandiri.

> Model dan metrik utama diimplementasikan menggunakan NumPy sesuai ketentuan tugas. scikit-learn tidak digunakan untuk menggantikan implementasi utama.

## Cara Menjalankan

1. Clone atau unduh repositori ini.
2. Pastikan Python dan Jupyter Notebook sudah terpasang.
3. Instal library yang diperlukan:

   ```bash
   pip install numpy pandas matplotlib jupyter
   ```

   Untuk menjalankan bagian bonus, instal juga:

   ```bash
   pip install scikit-learn
   ```

4. Pastikan file CSV berada satu folder dengan notebook.
5. Buka Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Buka `tugas_UAS.ipynb`, lalu jalankan seluruh sel secara berurutan menggunakan **Run All**.

## Ringkasan Pengerjaan dan Hasil

### Bagian A — K-Means Clustering

Dataset `Kopi_Data.csv` berisi 120 data pelanggan kedai kopi dengan fitur jumlah kunjungan per bulan dan rata-rata belanja per kunjungan.

Pengerjaan meliputi:
- Memuat dan mengeksplorasi dataset serta statistik deskriptif.
- Melakukan standardisasi fitur menggunakan implementasi `StandardScaler` berbasis NumPy.
- Menguji sensitivitas inisialisasi K-Means dengan 10 nilai `random_state` (84–93).
- Memilih jumlah cluster menggunakan Elbow Method dan Silhouette Score.
- Membuat profil cluster dan visualisasi hasil pengelompokan.
- Memprediksi segmen untuk lima data pelanggan baru.

**Hasil utama:**
- Jumlah cluster terbaik: **K = 4**.
- Silhouette Score: **0,6325**.
- Inertia terbaik yang dilaporkan: **23,6910**.

| Cluster | Nama Segmen | Jumlah Pelanggan |
|---|---|---:|
| 0 | Pelanggan Jarang & Hemat | 30 |
| 1 | Pelanggan Reguler Menengah | 31 |
| 2 | Pelanggan Sultan / High-Spender | 24 |
| 3 | Pelanggan Harian Hemat | 35 |

### Bagian B — PCA dan K-Means

Dataset `Smartphone_Data.csv` berisi 120 smartphone dengan tujuh fitur: Harga, RAM, Storage, Kamera, Baterai, Berat, dan Layar.

Pengerjaan meliputi:
- Analisis korelasi antarfitur.
- Standardisasi tujuh fitur.
- Implementasi PCA menggunakan NumPy.
- Analisis explained variance dan loading komponen utama.
- Clustering pada ruang PCA serta perbandingan dengan clustering pada tujuh fitur asli.
- Profiling segmen smartphone dan prediksi empat smartphone baru.

**Hasil utama:**
- Explained variance PC1: **44,52%**.
- Explained variance PC2: **34,43%**.
- Total explained variance dua komponen: **78,95%**.
- Total explained variance tiga komponen: **85,81%**.
- Jumlah cluster terbaik: **K = 4**.
- Silhouette Score: **0,7101**.
- Sebanyak **118 dari 120 smartphone (98,33%)** memiliki pengelompokan yang konsisten antara model PCA dan model tujuh fitur asli.

| Cluster | Nama Segmen | Jumlah Smartphone |
|---|---|---:|
| 0 | Mid-Range Compact & Kamera | 32 |
| 1 | Entry-Level Hemat | 30 |
| 2 | Flagship Premium & Kamera | 28 |
| 3 | Gaming / Power-Battery Besar | 30 |

### Bagian C — Q-Learning

Bagian ini menggunakan `Maze_Map.csv`, yaitu labirin berukuran 7 × 9. Agent belajar mencari jalur dari titik **S (Start)** menuju **G (Goal)** dengan mempertimbangkan sel kosong, tembok, lubang, dan lumpur.

Reward environment:
- Sel kosong dan start: **-1**
- Lumpur: **-10**
- Tembok: **-1**
- Lubang: **-20** dan episode berakhir
- Goal: **+20** dan episode berakhir

Pengerjaan meliputi:
- Memuat dan memvisualisasikan labirin.
- Modifikasi `GridWorld` agar mendukung sel lumpur.
- Pengujian random agent sebanyak 1.000 episode.
- Training Q-Learning sebanyak 500 episode.
- Visualisasi learning curve, value, policy, dan jalur hasil pembelajaran.
- Eksperimen variasi reward lumpur, learning rate (`alpha`), dan `epsilon_decay`.

**Hyperparameter utama Q-Learning:**

| Parameter | Nilai |
|---|---:|
| alpha | 0,1 |
| gamma | 0,9 |
| epsilon awal | 1,0 |
| epsilon decay | 0,99 |
| epsilon minimum | 0,05 |
| Jumlah episode | 500 |
| Maksimal langkah per episode | 100 |
| Random state | 84 |

**Hasil utama:**
- Agent mulai hampir selalu mencapai goal sejak sekitar episode **151–200**.
- Jalur akhir yang dipelajari: **10 langkah**.
- Total reward jalur: **+11**.
- Agent memilih jalur memutar dan **tidak melewati lumpur** karena reward totalnya lebih tinggi daripada jalur yang melewati lumpur.

### Bagian D — Pemahaman Konsep

Bagian ini membahas konsep:
1. Perbedaan supervised learning, unsupervised learning, dan reinforcement learning.
2. Inertia, Elbow Method, dan Silhouette Score.
3. Informasi yang hilang pada reduksi dimensi PCA.
4. Exploration dan exploitation pada Q-Learning.
5. Pengaruh desain reward terhadap perilaku agent.

### Bonus — Perbandingan dengan scikit-learn

Hasil implementasi mandiri dibandingkan dengan library scikit-learn pada proses scaling, K-Means, PCA, silhouette score, explained variance, loading, dan pembagian cluster.

Hasil utama yang dilaporkan menunjukkan nilai evaluasi dan struktur pengelompokan yang identik. Perbedaan yang mungkin muncul pada eksperimen dapat disebabkan oleh metode inisialisasi centroid serta ambiguitas tanda pada eigenvector PCA.

## Catatan

- Jalankan notebook dari awal hingga akhir agar seluruh output dan grafik tampil.
- Gunakan dataset CSV yang sesuai dan jangan mengubah nama file tanpa menyesuaikan kode notebook.
- Nilai hasil yang tercantum di README merupakan ringkasan dari analisis pada notebook.
- Pastikan repositori GitHub diatur menjadi **Public** sebelum mengumpulkan tautannya.

---
**Dibuat untuk memenuhi tugas UAS mata kuliah Machine Learning.**
