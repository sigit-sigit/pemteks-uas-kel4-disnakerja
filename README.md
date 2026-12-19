# Pemetaan Klaster dan Pemodelan Topik Kualifikasi Lowongan Kerja Portal Disnakerja

Proyek UAS Mata Kuliah **Pemrosesan Teks (Text Processing)** — **Kelas 2025F, Kelompok 4**  
**Dosen Pengampu:** Nurul Laili, S.Pd., M.Sc.

## Anggota Kelompok
| Nama | NIM |
| :--- | :--- |
| Anugerah Sigit Hadinata | 25031554032 |
| Athallah Putra Ramadhani Singgih | 25031554067 |
| Muhammad Syihabudin Ibrahim | 25031554188 |

## Ringkasan Proyek
Penelitian ini memetakan klaster dan topik kualifikasi lowongan kerja hasil *web scraping* dari portal **Disnakerja** (600 lowongan mentah, snapshot 17 November 2026 → 593 dokumen setelah *cleaning* → **585 dokumen final**, 4.315 kosakata, 0 *hapax*).

Pipeline analisis membandingkan dua skenario representasi teks untuk klasterisasi **K-Means** ($K = 2\text{--}15$) serta satu pemodelan topik **LDA Collapsed Gibbs Sampling** (`tomotopy`, $K = 3\text{--}15$):
- **S1 (TF-IDF + LSA):** TF-IDF (`min_df=2`, `max_df=0.85`) → TruncatedSVD 100 dimensi (40,8% varians) → normalisasi L2 → K-Means ($K = 3$).
- **S2 (Word2Vec Skip-Gram):** `sg=1`, 100 dimensi, `window=5`, 30 epoch → *mean pooling* → normalisasi L2 → K-Means ($K = 3$).
- **Topic Modeling (LDA):** Representasi BoW kosakata tunggal → seleksi aturan 1-SE menghasilkan **$K = 6$ topik** ($C_v = 0{,}6956$, kestabilan Jaccard $0{,}572$).
- **RQ3 (Kesesuaian Klaster vs Topik):** Uji Chi-Square, Cramér's V terkoreksi ($0{,}772$ pada S1; $0{,}753$ pada S2, $p < 0{,}001$), NMI, ARI, dan kemurnian rata-rata klaster.

## Struktur Repositori
```text
.
├── 0_Scraping_Lowongan_Disnakerja_Kel_JOSJIS.ipynb      # Web scraping portal Disnakerja
├── 1_EDA_Akhir_Disnakerja_Revisi_Final.ipynb            # EDA akhir, stopwords domain, phrase detection, MIN_DF=2
├── 2_Pembagian_Jalur_KMeans_Disnakerja_S1_S2_Final.ipynb # Ekstraksi fitur S1 & S2, K-Means, evaluasi lintas-ruang
├── 3_LDA_dan_RQ3_Disnakerja_S1_S2_Final.ipynb           # Pemodelan topik LDA (tomotopy) & uji kesesuaian RQ3
├── diagram_alur_penelitian.png                          # Diagram alur penelitian (Gambar 1)
├── hasil_eda/                                           # Dataset model final, statistik EDA, stopwords & grafik
├── hasil_klaster/                                       # Hasil evaluasi, profil klaster, model Word2Vec & grafik
└── hasil_lda/                                           # Evaluasi LDA, topik, probabilitas, crosstab & heatmap RQ3
```

## Cara Menjalankan
1. Jalankan notebook secara berurutan dari `0_Scraping...` → `1_EDA_Akhir...` → `2_Pembagian_Jalur_KMeans...` → `3_LDA_dan_RQ3...` (dapat dijalankan di Google Colab maupun Jupyter lokal).
2. Jika ingin langsung mereproduksi pemodelan tanpa *scraping* ulang, mulai dari Notebook 1 menggunakan `lowongan_disnakerja_final.csv` atau Notebook 2 menggunakan `hasil_eda/lowongan_disnakerja_model.csv`.
