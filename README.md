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
| Dimas Rizki Gemilang Bajuri | 5052241040 | [isi kontribusi] |
| Mochammad Alief Afghani | 5052241008 | [isi kontribusi] |
| Bassa Bhaskara Desno Gabrihi | 5052241030 | [isi kontribusi] |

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

- **Alat AI:** Claude (Anthropic). [Tambahkan alat AI lain yang dipakai tim, bila ada.]
- **Tujuan penggunaan:** meninjau kesesuaian metodologi dengan instruksi final project, menelusuri kelemahan evaluasi, membantu menulis kode analisis tambahan, dan menyunting teks penjelasan.
- **Bagian yang dibantu:** notebook (sel pemuatan data dengan cadangan CSV lokal; perbandingan antar-ruang representasi memakai ARI; uji stabilitas subsampel 80%; perbandingan k = 3 vs k = 4; perhitungan Cramér's V; sintesis post-hoc; rumusan pertanyaan analisis, rekomendasi, dan kesimpulan) serta README ini.
- **Verifikasi oleh tim:** [isi cara tim memeriksa, misalnya: menjalankan ulang notebook dari awal hingga akhir tanpa galat, mencocokkan angka pada infografis (Silhouette, ARI, tingkat kegagalan per cluster, Cramér's V) dengan output notebook, dan memeriksa ulang setiap interpretasi terhadap tabel profil cluster.]
