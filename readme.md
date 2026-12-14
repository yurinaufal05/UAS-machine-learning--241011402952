# Tugas UAS Machine Learning

Repositori pengumpulan Tugas UAS Mata Kuliah Machine Learning (`uas-machine-learning-241011402952`).

## Identitas Mahasiswa

* **Nama:** Yuri Naufal Akhdan

* **NIM:** 241011402952

* **Kelas:** 05TPLM003 (Reguler B)

* **`RANDOM_STATE`:** `52` (2 digit terakhir NIM)

## Struktur Repositori

```
uas-machine-learning-241011402952/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv

```

## Ringkasan Hasil

### 1. Bagian A – K-Means Clustering (`Kopi_Data.csv`)

* **Jumlah cluster terpilih:** `K = 4` (siku pada Elbow Method di `K=4` dengan inertia `23,6910`, dan Silhouette Score tertinggi `0,6325`).

* **Segmen Pelanggan:**

  * Cluster 0: *Pelanggan Reguler Seimbang* (31 pelanggan; rata-rata `13,87` kunjungan, belanja `Rp 75,81 rb`)

  * Cluster 1: *Pelanggan Harian Hemat* (35 pelanggan; rata-rata `21,80` kunjungan, belanja `Rp 27,91 rb`)

  * Cluster 2: *Pelanggan Jarang / Kasual* (30 pelanggan; rata-rata `4,47` kunjungan, belanja `Rp 47,37 rb`)

  * Cluster 3: *Pelanggan Loyal High-Spender* (24 pelanggan; rata-rata `10,33` kunjungan, belanja `Rp 121,79 rb`)

* **Pelanggan baru paling meragukan:** `P5` (selisih jarak ke 2 centroid terdekat hanya `0,1688`).

### 2. Bagian B – PCA + K-Means (`Smartphone_Data.csv`)

* **Explained Variance (2 Komponen):** `PC1 = 44,52%` + `PC2 = 34,43%` = **78,95%** (minimal 80% membutuhkan 3 komponen: `85,81%`).

* **Jumlah cluster terpilih:** `K = 4` (Silhouette Score `0,7091`, inertia `57,9853`).

* **Konsistensi PCA vs 7 Fitur Penuh:** `117 dari 120` smartphone (`97,5%`) masuk ke cluster yang sepadan (3 berbeda).

* **Prediksi Smartphone Baru:** `H1 → C1 (Entry-Level Ekonomis)`, `H2 → C0 (Flagship Kamera & Performa)`, `H3 → C2 (Power-User / Baterai Jumbo)`, `H4 → C3 (Mid-Range Ringkas)`.

### 3. Bagian C – Q-Learning (`Maze_Map.csv`)

* **Random Agent (1000 episode):** `59` goal, `923` hole, `18` time out.

* **Q-Learning (`alpha=0.1, gamma=0.9, decay=0.99, 500 ep`):** Rata-rata reward meningkat dari `-47,48` (50 ep awal) menjadi `+9,42` (50 ep akhir).

* **Jalur Optimal (`agent.play`):** **10 langkah**, **total reward `+11`**, **menghindari lumpur** (memutar lewat kolom 2), sesuai perhitungan manual.

* **Titik impas reward lumpur:** `-3` (kedua jalur menghasilkan total reward `+11`).