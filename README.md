# Klasifikasi Peran Developer pada Jaringan Sosial GitHub Menggunakan Graph Convolutional Network (GCN)

## Deskripsi Proyek

Proyek ini membahas klasifikasi peran developer pada jaringan sosial GitHub menggunakan pendekatan **Graph Neural Network (GNN)**, khususnya **Graph Convolutional Network (GCN)**.

Penelitian ini bertujuan mengklasifikasikan pengguna GitHub ke dalam dua kategori, yaitu Web Developer dan Machine Learning Developer, dengan memanfaatkan informasi atribut pengguna serta struktur hubungan antar-pengguna dalam jaringan.

GCN digunakan sebagai metode utama dan dibandingkan dengan **Multi-Layer Perceptron (MLP)** sebagai baseline yang hanya memanfaatkan fitur atribut node tanpa mempertimbangkan struktur graf.

## Identitas Proyek

| Keterangan | Detail |
|---|---|
| Program Studi | S1 Sains Data |
| Fakultas | FMIPA |
| Universitas | Universitas Negeri Surabaya |
| Kelas | 2024D |
| Kelompok | Kelompok 1 |
| Topik | Node Classification |
| Metode Utama | Graph Convolutional Network (GCN) |
| Metode Pembanding | Multi-Layer Perceptron (MLP) |

## Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | Eka Aliya | 24031554012 |
| 2 | Sasmita Kusuma Jati | 24031554052 |
| 3 | Salsabila Alika Seftizianka | 24031554117 |
| 4 | Sabrina Miftahul Janna | 24031554148 |
| 5 | Atya Azharina Aziz | 24031554194 |

## Dataset

Dataset yang digunakan adalah **GitHub Social Network (MUSAE)** dari Stanford Network Analysis Project (SNAP).

Sumber dataset: https://snap.stanford.edu/data/github-social.html

Dataset menggambarkan jaringan sosial developer GitHub dengan karakteristik berikut:

| Komponen | Jumlah |
|---|---:|
| Node (Developer) | 37.700 |
| Edge (Mutual Following) | 289.003 |
| Fitur per Node | 4.005 |

### Distribusi Label

Dataset memiliki dua kategori developer:

- **Web Developer (0):** 27.961 node (74,2%).
- **Machine Learning Developer (1):** 9.739 node (25,8%).

Distribusi kelas yang tidak seimbang menjadi salah satu pertimbangan dalam proses pemodelan.

## Metodologi Penelitian

Tahapan penelitian yang dilakukan meliputi:

1. Pengumpulan dan pemuatan dataset.
2. Pemeriksaan dan validasi data.
3. Exploratory Data Analysis (EDA).
4. Visualisasi struktur graf menggunakan sampel jaringan.
5. Preprocessing fitur menggunakan TruncatedSVD dan StandardScaler.
6. Pembagian data menjadi training (60%), validation (20%), dan testing (20%).
7. Perhitungan class weight untuk menangani ketidakseimbangan kelas.
8. Pemodelan menggunakan GCN dan MLP.
9. Pelatihan dan validasi menggunakan early stopping.
10. Evaluasi serta perbandingan performa kedua model.

Eksperimen dilakukan menggunakan lima random seed, yaitu 42, 43, 44, 45, dan 46.

## Arsitektur Model

### Graph Convolutional Network (GCN)

GCN memanfaatkan fitur node dan struktur hubungan antar-node melalui mekanisme agregasi informasi dari node tetangga.

Arsitektur:
- Input layer: 128 fitur
- Hidden layer: 64 neuron
- Output layer: 2 kelas
- Activation function: ReLU
- Dropout: 0,5

### Multi-Layer Perceptron (MLP)

MLP digunakan sebagai model pembanding yang hanya memanfaatkan fitur atribut node tanpa menggunakan struktur graf.

Arsitektur:
- Input layer: 128 fitur
- Hidden layer: 64 neuron
- Output layer: 2 kelas
- Activation function: ReLU
- Dropout: 0,5

### Konfigurasi Pelatihan

| Parameter | Nilai |
|---|---|
| Optimizer | Adam |
| Learning Rate | 0,01 |
| Weight Decay | 0,0005 |
| Maximum Epoch | 200 |
| Dropout | 0,5 |
| Loss Function | Weighted Cross-Entropy |
| Early Stopping Patience | 20 Epoch |
| Random Seed | 42–46 |

## Hasil dan Evaluasi

Evaluasi dilakukan menggunakan beberapa metrik, yaitu Accuracy, Precision, Recall, F1-score, Macro-F1, ROC-AUC, dan PR-AUC.

### Perbandingan Performa Model

Hasil rata-rata dan standar deviasi dari lima random seed:

| Metrik | MLP | GCN |
|---|---:|---:|
| Accuracy | 0,8274 ± 0,0039 | **0,8461 ± 0,0064** |
| Macro-F1 | 0,7863 ± 0,0050 | **0,8099 ± 0,0072** |
| Precision-Web | 0,9083 ± 0,0035 | **0,9229 ± 0,0036** |
| Recall-Web | 0,8534 ± 0,0027 | **0,8647 ± 0,0073** |
| F1-Web | 0,8800 ± 0,0026 | **0,8928 ± 0,0047** |
| Precision-ML | 0,6414 ± 0,0062 | **0,6713 ± 0,0127** |
| Recall-ML | 0,7526 ± 0,0102 | **0,7926 ± 0,0101** |
| F1-ML | 0,6925 ± 0,0074 | **0,7269 ± 0,0098** |
| ROC-AUC | 0,8850 ± 0,0061 | **0,9070 ± 0,0052** |
| PR-AUC | 0,7732 ± 0,0084 | **0,7793 ± 0,0164** |

### Analisis Hasil

Berdasarkan hasil eksperimen, GCN menghasilkan performa yang lebih baik dibandingkan MLP pada seluruh metrik evaluasi yang ditampilkan.

Peningkatan paling relevan terlihat pada kelas Machine Learning Developer sebagai kelas minoritas. GCN memperoleh F1-score sebesar 0,7269, sedangkan MLP memperoleh 0,6925.

Selain itu, GCN memperoleh ROC-AUC sebesar 0,9070, lebih tinggi dibandingkan MLP sebesar 0,8850.

Hasil tersebut menunjukkan bahwa informasi struktur jaringan memberikan kontribusi terhadap peningkatan kemampuan klasifikasi peran developer pada dataset Git
