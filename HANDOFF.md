# Handoff Analisis Clustering AI4I 2020

## 1. Ringkasan Proyek

Penelitian ini menggunakan **AI4I 2020 Predictive Maintenance Dataset** dari UCI Machine Learning Repository (ID 601) untuk menemukan pola kondisi operasional mesin melalui *unsupervised clustering*. Fokus penelitian adalah membandingkan algoritma, memahami karakteristik cluster, dan merumuskan interpretasi serta rekomendasi industri yang relevan.

Penelitian ini **bukan** proyek klasifikasi atau prediksi kegagalan. Variabel target hanya dianalisis setelah model clustering utama ditetapkan.

### Berkas utama

- Notebook analisis: [Cluster Analysis AI4I.ipynb](./Cluster%20Analysis%20AI4I.ipynb)
- Dependensi Python: [requirements.txt](./requirements.txt)

## 2. Tujuan dan Kebijakan Data

Tujuan analisis:

1. Membandingkan K-Means, K-Medoids, Hierarchical Clustering, dan DBSCAN.
2. Menilai pengaruh StandardScaler, RobustScaler, dan PCA terhadap hasil clustering.
3. Memprofilkan cluster menggunakan nilai fitur pada skala asli.
4. Menafsirkan pola operasional secara hati-hati dan merumuskan rekomendasi yang dapat diuji.
5. Menggunakan variabel target hanya untuk analisis *post-hoc* pada seluruh observasi.

### Fitur untuk clustering utama

Lima fitur numerik yang digunakan:

- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear

`UID` dan `Product ID` adalah identifier. `Type` dan target (`Machine failure`, `TWF`, `HDF`, `PWF`, `OSF`, `RNF`) tidak digunakan sebagai input clustering, dalam preprocessing, atau untuk pemilihan model. Fitur `Type` hanya menjadi bagian analisis asosiasi *post-hoc*.

Fitur turunan seperti selisih suhu dan perkiraan daya dievaluasi korelasinya, tetapi tidak ditambahkan ke matriks utama. Menyertakan fitur turunan bersama fitur asal dapat memberi bobot berlebih pada aspek yang sama dalam penghitungan jarak.

## 3. Struktur dan Alur Notebook

Notebook disusun dalam urutan berikut:

1. Gambaran umum, prinsip metodologis, konfigurasi, dan fungsi bantuan.
2. Pemuatan data AI4I dari UCI dan inspeksi awal.
3. EDA dan evaluasi kualitas data: statistik, nilai hilang, duplikasi, distribusi, kemencengan, pencilan IQR, serta pemeriksaan nilai tidak valid.
4. Pemisahan fitur clustering dari identifier dan target serta evaluasi fitur turunan.
5. Eksperimen A: clustering baseline dengan StandardScaler.
6. Eksperimen B: eksperimen terkontrol menggunakan RobustScaler.
7. Eksperimen C: analisis PCA dan clustering pada komponen yang dipertahankan.
8. Konsolidasi metrik, analisis stabilitas, dan pemilihan model untuk profiling.
9. Profiling cluster utama menggunakan fitur pada skala asli serta visualisasi.
10. Interpretasi industrial, wawasan bisnis, rekomendasi, dan analisis target *post-hoc*.
11. Kesimpulan dan keterbatasan penelitian.

### Fungsi bantuan utama

- `evaluate_data_quality()` merangkum kualitas fitur dan pemeriksaan nilai yang tidak valid.
- `evaluate_clustering()` menghitung jumlah cluster, proporsi noise, metrik internal, ukuran cluster, dan runtime.
- `run_partition_experiments()` menjalankan K-Means, K-Medoids, dan Ward untuk rentang jumlah cluster.
- `run_dbscan_grid()` mengevaluasi kombinasi `eps` dan `min_samples`.
- `compute_stability_ari()` membandingkan konsistensi assignment antar-random seed menggunakan Adjusted Rand Index (ARI).
- `profile_clusters_unscaled()` menghitung statistik cluster dari nilai fitur asli, bukan nilai yang telah diskalakan.

## 4. Rancangan Eksperimen

### StandardScaler — baseline

Lima fitur numerik distandardisasi dan digunakan sebagai input utama. PCA dua dimensi pada eksperimen ini **hanya untuk visualisasi**, bukan sebagai input clustering. K-Means, K-Medoids, dan Hierarchical Clustering diuji pada `k = 2..6`; DBSCAN diuji dengan grid `eps = [0.5, 0.6, 0.7, 0.8]` dan `min_samples = [5, 10]`.

Untuk Hierarchical Clustering, linkage Ward, complete, dan average dibandingkan pada beberapa nilai `k`. Dendrogram ditampilkan dari sampel 500 observasi agar lebih terbaca dan layak secara komputasi.

### RobustScaler

RobustScaler digunakan sebagai eksperimen sensitivitas pencilan. Rentang parameter umum dipertahankan agar hasil dapat dibandingkan secara terkontrol. Namun, skala jarak berubah, sehingga nilai `eps` DBSCAN tidak memiliki arti identik antarrepresentasi.

### PCA untuk clustering

PCA diterapkan setelah StandardScaler. Jumlah komponen dipilih untuk mencapai ambang variansi kumulatif 90%. Pada eksekusi yang tercatat, tiga komponen menjelaskan sekitar 95,02% variansi. Clustering dijalankan pada komponen tersebut. Representasi PCA ini adalah eksperimen terpisah dari PCA dua dimensi untuk visualisasi.

### Metrik dan pencatatan hasil

Eksperimen mencatat Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Index, jumlah cluster, distribusi ukuran, persentase noise DBSCAN, dan runtime. Hasil dikumpulkan dalam `EXPERIMENTS_LOG` dan dibandingkan dalam satu tabel.

Untuk DBSCAN, metrik `Core` dihitung setelah titik noise (`label = -1`) dikeluarkan. Silhouette yang memasukkan noise sebagai satu label perlu ditafsirkan hati-hati. Skor dari ruang fitur yang berbeda juga tidak sepenuhnya sebanding; pemilihan model tidak sebaiknya bergantung pada satu metrik saja.

Analisis stabilitas menggunakan 10 random seed untuk K-Means dan K-Medoids pada baseline StandardScaler. Analisis tersebut mengukur kestabilan terhadap seed, bukan kestabilan melalui resampling data.

## 5. Hasil yang Tercatat

### Perbandingan algoritma pada baseline

- **K-Means:** Silhouette 0,2622 pada `k=3` dan 0,2376 pada `k=4`; Calinski-Harabasz tertinggi yang dilaporkan adalah 3831,0 pada `k=3`. Runtime sekitar 0,04–0,08 detik dan ARI rata-rata antar-seed 0,9974 pada `k=3`, serta 0,9830 pada `k=4`.
- **K-Medoids (`alternate`):** ARI rata-rata antar-seed 1,0000 pada analisis stabilitas. Pada populasi 10.000 observasi, runtime lebih lama daripada K-Means (sekitar 2,3–7,1 detik pada hasil yang tercatat).
- **Hierarchical (`Ward`):** ukuran cluster pada `k=4` tercatat sekitar 1.846–3.022 observasi, dengan Silhouette 0,1529–0,1905 pada rentang yang dilaporkan.
- **DBSCAN:** pada populasi penuh, mayoritas observasi (sekitar 94–99%) berada dalam satu cluster utama. Persentase noise yang tercatat sekitar 0,84–11,61%. Hasil ini kurang sesuai untuk membagi seluruh populasi menjadi segmen seimbang, tetapi dapat membantu mengidentifikasi observasi terpencil.

### Perbandingan preprocessing dan PCA

- RobustScaler menghasilkan beberapa skor internal yang lebih tinggi secara numerik, misalnya Silhouette K-Means `k=2` sebesar 0,2994, tetapi ukuran cluster dapat lebih timpang. Perubahan ruang jarak membatasi perbandingan langsung dengan StandardScaler.
- Tiga komponen PCA menjelaskan sekitar 95,02% variansi. Pada K-Means `k=3`, Silhouette tercatat meningkat dari 0,2622 menjadi 0,2803 dan Davies-Bouldin turun dari 1,2437 menjadi 1,1776. Perbaikan ini moderat; PCA tidak otomatis menjadi representasi yang lebih baik untuk interpretasi sensor.

### Profil K-Means `k=4`

K-Means `k=4` dengan StandardScaler dipakai sebagai **model profiling utama**, bukan klaim bahwa model ini unggul pada semua kriteria. Ukuran dan ciri umumnya:

| Cluster | Jumlah | Persentase | Ciri dominan pada profil |
|---|---:|---:|---|
| 0 | 3.535 | 35,35% | Suhu lebih rendah, beban mekanik moderat |
| 1 | 2.384 | 23,84% | Suhu tinggi dan keausan pahat relatif lanjut |
| 2 | 2.368 | 23,68% | Suhu tinggi dan keausan pahat relatif rendah |
| 3 | 1.713 | 17,13% | Kecepatan putar tinggi dan torsi rendah |

Nama cluster bersifat deskriptif terhadap statistik fitur. Nama tersebut tidak menyatakan tingkat risiko atau sebab kegagalan.

### Analisis target *post-hoc*

Setelah cluster utama ditetapkan, notebook membandingkan distribusi `Machine failure` dan mode kegagalan antar-cluster menggunakan tabulasi serta uji Chi-Square. Hasil yang tercatat:

- Cluster dan `Machine failure`: `chi-square = 65,18`, `p = 4,59e-14`.
- Cluster dan `Type`: `chi-square = 9,15`, `p = 0,165`.

Temuan ini menunjukkan asosiasi statistik pada data tersebut, bukan sebab-akibat dan bukan bukti bahwa clustering memprediksi kegagalan. Target tidak digunakan untuk memilih model atau mengubah assignment cluster.

## 6. Perubahan Terkait `df_fail`

Analisis yang membentuk ulang cluster hanya pada baris `Machine failure == 1` telah dihapus, termasuk:

- perbandingan algoritma dan linkage pada subset kegagalan;
- tuning DBSCAN yang diurutkan berdasarkan ARI terhadap mode kegagalan;
- visualisasi dan profiling subtipe kegagalan;
- konfigurasi serta narasi kesimpulan yang hanya terkait eksperimen tersebut.

Penghapusan ini menjaga fokus pada segmentasi kondisi operasional seluruh populasi. Analisis target pada seluruh observasi tetap dipertahankan sebagai evaluasi kualitatif/*post-hoc*.

## 7. Validasi Terakhir

Setelah revisi, notebook dijalankan ulang dari awal hingga akhir:

- 18 dari 18 cell kode berhasil dieksekusi.
- Tidak ada error eksekusi yang tersimpan.
- Tabel eksperimen mencatat 69 konfigurasi.
- Hasil uji asosiasi *post-hoc* tetap dihasilkan.
- Pencarian notebook tidak menemukan referensi tersisa ke `df_fail`, konfigurasi grid khusus subset tersebut, atau hasil subtipe kegagalan.

## 8. Batasan dan Hal yang Perlu Diingat

1. Dataset AI4I bersifat sintetis; rekomendasi perlu divalidasi pada data mesin aktual sebelum diterapkan.
2. Data bersifat *cross-sectional*, sehingga perubahan kondisi mesin sepanjang waktu tidak dianalisis.
3. Mayoritas observasi berada dalam kondisi tanpa kegagalan dan pola operasional relatif kontinu; cluster tidak selalu memiliki batas alami yang tegas.
4. Metrik internal mengukur aspek geometri cluster, bukan kegunaan bisnis secara langsung.
5. Perbandingan metrik antar-StandardScaler, RobustScaler, dan PCA perlu mempertimbangkan bahwa representasi jaraknya berbeda.
6. Rekomendasi operasional dan ambang yang disebutkan dalam narasi adalah hipotesis untuk dievaluasi, bukan batas aman yang telah divalidasi.
7. Uji Chi-Square menilai asosiasi; frekuensi harapan dan ukuran efek perlu dipertimbangkan saat menafsirkan signifikansi, terutama pada kategori langka.

## 9. Langkah Lanjutan yang Disarankan

1. Tinjau kembali tabel evaluasi lengkap dan dokumentasikan alasan pemilihan K-Means `k=4` sebagai model profiling utama dibanding solusi lain.
2. Periksa ukuran efek dan asumsi uji Chi-Square, lalu sajikan proporsi kegagalan per cluster beserta pembanding global.
3. Validasi interpretasi cluster dan rekomendasi dengan pakar proses/manufaktur; hindari menyebut cluster sebagai “berisiko tinggi” tanpa bukti yang memadai.
4. Jika tersedia, uji temuan pada data sensor industri nyata dan data deret waktu.
5. Jalankan ulang notebook dari atas ke bawah setelah perubahan berikutnya agar hasil tabel, metrik, dan visualisasi tetap sinkron.
