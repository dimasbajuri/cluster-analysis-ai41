# Analisis Clustering Kondisi Operasional Mesin — AI4I 2020

Final Project Mata Kuliah Unsupervised Machine Learning (SD234502)
S1 Sains Data, Departemen Statistika, FSAD, ITS — Gasal 2026/2027

## Tujuan Proyek

**Pertanyaan analisis:** Kondisi operasi mesin (suhu udara, suhu proses, kecepatan putar, torsi, dan keausan alat) membentuk rezim operasi apa saja, dan rezim mana yang perlu diprioritaskan untuk pemeliharaan?

Proyek ini mengelompokkan 10.000 catatan proses manufaktur tanpa memakai label kegagalan, membandingkan beberapa pendekatan clustering (K-Means, K-Medoids, Hierarchical Ward, DBSCAN) pada tiga representasi data (StandardScaler, RobustScaler, dan PCA), lalu memprofilkan cluster terpilih pada satuan asli. Label kegagalan hanya dipakai setelah model ditetapkan, sebagai pemeriksaan post-hoc.

**Hasil utama:** K-Means dengan k = 4 pada lima fitur sensor terstandardisasi menghasilkan empat rezim operasi. Rezim "suhu tinggi + pahat aus" memiliki tingkat kegagalan tertinggi (5,70%; 1,68× rata-rata global) dan menjadi prioritas penggantian pahat preventif. Rincian dan keterbatasannya ada di bagian 13 notebook.

## Anggota dan Kontribusi

| Nama | NRP | Kontribusi |
|---|---|---|
| Dimas Rizki Gemilang Bajuri | 5052241040 | Membangun notebook analisis utama: pemuatan dan eksplorasi data, pemeriksaan kualitas data dan outlier, persiapan fitur, tiga eksperimen ruang representasi (StandardScaler, RobustScaler, PCA), implementasi K-Means, K-Medoids, Hierarchical (perbandingan linkage), dan DBSCAN (grid eps dan min_samples), stabilitas antar-seed, serta profiling cluster dan uji post-hoc. Membuat dan mengelola repositori GitHub beserta `requirements.txt`. |
| Bassa Bhaskara Desno Gabrihi | 5052241030 | Meninjau kesesuaian notebook dengan instruksi final project, lalu memperbaikinya: menambahkan pertanyaan analisis dan unit observasi, cadangan data lokal, perbandingan antar-ruang dengan ARI, uji stabilitas subsampel 80%, justifikasi pemilihan k = 4, Cramér's V, sintesis post-hoc, serta kesimpulan, rekomendasi, dan keterbatasan. Menyusun README, memverifikasi seluruh angka terhadap output notebook, dan merancang konten serta alur infografis. |
| Mochammad Alief Afghani | 5052241008 | Mengembangkan infografis hingga versi final: menyusun tata letak, ilustrasi, grafik, dan tipografi agar terbaca saat ditayangkan, memastikan angka dan label konsisten dengan notebook, serta menyiapkan PDF satu halaman portrait untuk pengumpulan. |

## Sumber Data

AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository (ID 601), lisensi CC BY 4.0.
https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

Dataset bersifat sintetis (dibuat untuk mencerminkan kondisi pemeliharaan prediktif di industri) dan tidak memuat data pribadi.

## Tautan Notebook

- GitHub: https://github.com/dimasbajuri/cluster-analysis-ai41/blob/main/Cluster%20Analysis%20AI4I.ipynb
- Buka di Google Colab: https://colab.research.google.com/github/dimasbajuri/cluster-analysis-ai41/blob/main/Cluster%20Analysis%20AI4I.ipynb

## Cara Menjalankan Analisis

### Google Colab
1. Buka tautan Colab di atas.
2. Jalankan `!pip install scikit-learn-extra ucimlrepo` pada sel kode baru di paling atas.
3. Pilih **Runtime → Run all**.

### Lokal
```bash
git clone https://github.com/dimasbajuri/cluster-analysis-ai41.git
cd cluster-analysis-ai41
pip install -r requirements.txt
jupyter notebook "Cluster Analysis AI4I.ipynb"
```
Lalu jalankan semua sel dari atas ke bawah. Eksekusi penuh membutuhkan sekitar 5–6 menit.

### Akses data
Notebook mengambil data langsung dari UCI melalui `ucimlrepo`. Jika koneksi gagal (misalnya tanpa internet atau galat sertifikat SSL di Windows), notebook otomatis membaca salinan lokal `ai4i2020.csv`. Unduh file tersebut dari halaman UCI di atas dan letakkan di folder yang sama dengan notebook.

## Struktur Repositori

| File | Isi |
|---|---|
| `Cluster Analysis AI4I.ipynb` | Notebook analisis lengkap, dari pemuatan data hingga kesimpulan |
| `requirements.txt` | Daftar pustaka Python beserta versinya |
| `ai4i2020.csv` | Salinan lokal dataset (opsional, cadangan bila UCI tidak dapat diakses) |
| `README.md` | Dokumen ini |

## Deklarasi Penggunaan AI

- **Alat AI:** ChatGPT (OpenAI), Gemini (Google), dan Claude (Anthropic).
- **Tujuan penggunaan:**
  - ChatGPT: berdiskusi untuk menyusun *workflow* dan kerangka (*framework*) awal analisis, serta mengevaluasi hasil analisis yang dirasa belum sesuai dengan tujuan awal tim.
  - Gemini: menyempurnakan kode yang sudah ditulis tim di awal.
  - Claude: meninjau kesesuaian metodologi dengan instruksi final project, menambahkan pemeriksaan evaluasi, dan membantu penyuntingan teks.
- **Bagian yang dibantu:** rencana awal analisis, sebagian besar kode notebook, dan evaluasi hasil analisis. Secara khusus, Claude membantu bagian pemuatan data dengan cadangan CSV lokal, perbandingan antar-ruang representasi (ARI), uji stabilitas subsampel 80%, perbandingan k = 3 vs k = 4, Cramér's V, sintesis post-hoc, kesimpulan, README ini, serta penyusunan tata letak infografis (seluruh angka diambil dari output notebook).
- **Verifikasi oleh tim:** hasil diskusi *framework*/*workflow* ditelaah kembali sampai masuk akal dan konsisten; kode hasil AI dibaca dan dipahami kembali untuk memastikan masih sesuai dengan keinginan tim dan alur kode awal; notebook dijalankan ulang dari awal hingga akhir tanpa galat; dan angka pada infografis dicocokkan dengan output notebook.
