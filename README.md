<p align="center">
  <img src="assets/banner.png" alt="Inspiration4 Microbiome ML" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-boosting-1E8449" alt="XGBoost">
  <img src="https://img.shields.io/badge/SHAP-interpretability-6C3483" alt="SHAP">
  <img src="https://img.shields.io/badge/Data-NASA%20OSDR%20OSD--572-0B3D91" alt="NASA OSDR">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/status-work%20in%20progress-F4B400" alt="Status">
</p>

# Inspiration4 Microbiome ML

**Analisis Pergeseran Mikrobioma Awak dan Kapsul Misi Inspiration4 Berdasarkan Fase Misi Menggunakan Machine Learning yang Dapat Diinterpretasi**

Repositori ini berisi kode, notebook, hasil, dan naskah untuk proyek UAS **Pembelajaran Mesin** (S1 Sains Data, Fakultas Ilmu Komputer, UPN "Veteran" Jakarta, TA 2026/2027, Kelas A). Penelitian menganalisis bagaimana profil mikrobioma awak dan lingkungan kapsul bergeser antar-fase misi Inspiration4, lalu membandingkan beberapa model klasifikasi dengan validasi berbasis subjek dan interpretasi SHAP.

> Status: **work in progress**. Bagian yang bertanda `[ ]` masih perlu diisi tim.

---

## Daftar Isi

- [Pertanyaan Penelitian](#pertanyaan-penelitian)
- [Dataset](#dataset)
- [Struktur Repositori](#struktur-repositori)
- [Metodologi Ringkas](#metodologi-ringkas)
- [Instalasi](#instalasi)
- [Alur Menjalankan Proyek](#alur-menjalankan-proyek)
- [Reproduksibilitas](#reproduksibilitas)
- [Hasil](#hasil)
- [Keterbatasan](#keterbatasan)
- [Tim](#tim)
- [Sitasi](#sitasi)

---

## Pertanyaan Penelitian

1. **RQ1.** Bagaimana komposisi mikrobioma awak dan lingkungan kapsul bergeser antar-fase misi?
2. **RQ2.** Seberapa baik model *machine learning* (regresi logistik, SVM, XGBoost) membedakan fase misi berdasarkan profil mikrobioma dengan validasi berbasis subjek?
3. **RQ3.** Fitur mikrobioma mana yang paling berkontribusi terhadap pembedaan fase misi menurut interpretasi SHAP?
4. **RQ4.** Apakah pola pergeseran mikrobioma awak berbeda dari pola pada lingkungan kapsul?
5. **RQ5.** Apakah fitur penting menurut SHAP konsisten dengan hasil analisis statistik diferensial kelimpahan?

## Dataset

Data berasal dari NASA Open Science Data Repository (OSDR): **OSD-572** (sampel awak) dan **OSD-573** (sampel lingkungan kapsul). Pemodelan memakai dua file hasil preprocessing, `crew_prepared.csv` dan `capsule_prepared.csv`.

| | Kru | Kapsul |
|---|---|---|
| Sampel | 299 | 38 |
| Fitur (spesies, CLR) | 123 | 97 |
| Unit kelompok (`subjek`) | 4 awak | 10 permukaan |
| Lokasi | 10 lokasi tubuh | 10 permukaan |
| Kelas `fase` | Pre-flight 113, In-flight 73, Post-flight 113 | Pre-flight 18, In-flight 20 |
| Tugas klasifikasi | 3 kelas | Biner |

Perhatikan bahwa kapsul tidak memiliki sampel Post-flight, sehingga perbandingan awak dan kapsul (RQ4) dibatasi pada Pre-flight vs In-flight. Data mentah dan kamus data lengkap ada di [`data/README.md`](data/README.md).

## Struktur Repositori

```
inspiration4-microbiome-ml/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── assets/                   # gambar untuk README (banner, diagram)
│
├── data/
│   ├── raw/                  # data asli dari OSDR (tidak di-commit)
│   ├── processed/            # data hasil preprocessing
│   └── README.md             # sumber, kamus data, cara unduh
│
├── notebooks/
│   ├── 01_data_acquisition_preprocessing/
│   ├── 02_eda/
│   ├── 03_feature_engineering/
│   ├── 04_modeling/
│   ├── 05_evaluation/
│   └── 06_interpretation/
│
├── results/
│   ├── figures/
│   └── tables/
│
├── reports/
│   ├── literature_review.md
│   ├── methodology.md
│   └── manuscript.md
│
└── references/
    └── references.bib
```

## Metodologi Ringkas

<p align="center">
  <img src="assets/pipeline.png" alt="Alur penelitian" width="100%">
</p>

1. **Akuisisi dan audit data.** Unduh OSD-572 dan OSD-573, gabungkan tabel kelimpahan dengan metadata, periksa nilai hilang, nol, dan distribusi kelas.
2. **Preprocessing.** Tabel taksonomi MetaPhlAn disaring ke tingkat spesies (kru 953 menjadi 123 spesies, kapsul 459 menjadi 97), nilai nol ditangani dengan pseudocount, lalu ditransformasi *centered log-ratio* (CLR). Hasilnya tersimpan sebagai `crew_prepared.csv` dan `capsule_prepared.csv`. CLR tidak diterapkan ulang saat pemodelan, hanya standardisasi fitur di dalam fold.
3. **EDA dan analisis pergeseran.** Keragaman alfa dan beta, PCA/PCoA untuk visualisasi, PERMANOVA, dan uji diferensial kelimpahan (misalnya ANCOM-BC).
4. **Pemodelan.** Kru diklasifikasikan ke 3 fase, kapsul ke 2 fase. Tiga algoritma dengan satu *baseline*:
   - Dummy classifier (baseline)
   - Regresi logistik (L2 atau elastic net)
   - Support Vector Machine (kernel linear dan RBF)
   - XGBoost
5. **Validasi.** *Grouped cross-validation* dengan kelompok = kolom `subjek` (kru: 4 fold *leave-one-subject-out*, kapsul: 10 fold *leave-one-surface-out*) dan *nested cross-validation* untuk tuning. Seleksi fitur dan PCA dijalankan **di dalam fold**. Kolom `waktu`, `subjek`, `lokasi`, dan `sample_id` **tidak dipakai sebagai fitur** (`waktu` menentukan `fase` secara sempurna). Sampel awak dan kapsul dimodelkan secara terpisah, dan kinerja kru juga dilaporkan per lokasi tubuh.
6. **Evaluasi.** Macro-F1 dan akurasi seimbang sebagai metrik utama, ditambah presisi, recall, matriks konfusi, ROC-AUC bila sesuai, selang kepercayaan bootstrap, dan uji permutasi.
7. **Interpretasi.** SHAP pada model terbaik, lalu triangulasi dengan hasil uji diferensial kelimpahan.

### Mengapa validasi berbasis subjek

Sampel dari subjek yang sama saling berkorelasi. Jika tersebar di data latih dan uji, model bisa belajar mengenali individu, bukan pola pergeseran antar-fase. Karena itu seluruh evaluasi memakai *grouped cross-validation*.

<p align="center">
  <img src="assets/validation.png" alt="Perbandingan random split dan grouped CV" width="90%">
</p>

Detail lengkap ada di [`reports/methodology.md`](reports/methodology.md).

## Instalasi

Prasyarat: Python 3.10 atau lebih baru.

```bash
# 1. Clone repositori
git clone https://github.com/<username>/inspiration4-microbiome-ml.git
cd inspiration4-microbiome-ml

# 2. Buat virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Pasang dependensi
pip install -r requirements.txt
```

Pustaka utama yang dipakai: `numpy`, `pandas`, `scipy`, `scikit-learn`, `xgboost`, `shap`, `statsmodels`, `matplotlib`, `seaborn`, dan `jupyter`. Versi yang tepat dikunci di `requirements.txt`.

## Alur Menjalankan Proyek

Jalankan notebook secara berurutan. Setiap folder menghasilkan keluaran yang dipakai folder berikutnya.

| Tahap | Folder | Keluaran |
|---|---|---|
| 1 | `notebooks/01_data_acquisition_preprocessing/` | Dataset bersih di `data/processed/`, data audit |
| 2 | `notebooks/02_eda/` | Grafik eksplorasi, hasil PERMANOVA dan uji diferensial |
| 3 | `notebooks/03_feature_engineering/` | Fitur akhir, transformer seleksi fitur dan PCA |
| 4 | `notebooks/04_modeling/` | Model terlatih dan hasil tuning |
| 5 | `notebooks/05_evaluation/` | Tabel metrik, matriks konfusi, CI, uji permutasi |
| 6 | `notebooks/06_interpretation/` | Plot SHAP dan triangulasi |

Gambar disimpan ke `results/figures/` dan tabel ke `results/tables/`.

## Reproduksibilitas

- Semua *seed* acak ditetapkan secara eksplisit (`random_state = [ ]`).
- Versi pustaka dikunci di `requirements.txt`.
- Skema validasi yang sama dipakai untuk semua model agar perbandingan adil.
- Jangan memakai pemisahan acak (*random split*) pada data longitudinal.

## Hasil

Ringkasan hasil akan diisi setelah eksperimen selesai.

**Kru (3 kelas, leave-one-subject-out):**

| Model | Macro-F1 | Akurasi seimbang | Presisi | Recall |
|---|---|---|---|---|
| Dummy | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| Regresi logistik | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| SVM | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| XGBoost | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

**Kapsul (biner, leave-one-surface-out, eksploratif):**

| Model | Macro-F1 | Akurasi seimbang | Presisi | Recall |
|---|---|---|---|---|
| Dummy | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| Regresi logistik | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| SVM | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| XGBoost | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

### Galeri hasil

> Gambar di bawah akan tampil setelah file dari notebook disimpan ke `results/figures/` dengan nama yang sama.

| Pergeseran komposisi | Matriks konfusi | Ringkasan SHAP |
|:---:|:---:|:---:|
| <img src="results/figures/pcoa_fase_misi.png" alt="PCoA per fase misi" width="300"> | <img src="results/figures/confusion_matrix_best.png" alt="Matriks konfusi model terbaik" width="300"> | <img src="results/figures/shap_summary.png" alt="Ringkasan SHAP" width="300"> |
| PCoA per fase misi (RQ1, RQ4) | Model terbaik (RQ2) | Fitur teratas (RQ3) |

Naskah lengkap: [`reports/manuscript.md`](reports/manuscript.md).

## Keterbatasan

- Hanya 4 awak, sehingga grouped CV pada kru menghasilkan 4 fold dan temuan bersifat **eksploratif**.
- Data kapsul sangat kecil (38 sampel, 97 fitur) dan tidak memiliki fase Post-flight.
- Lokasi tubuh adalah pengacau kuat pada mikrobioma, sehingga kinerja perlu dilihat juga per lokasi.
- Struktur data longitudinal dan kelas yang tidak seimbang dapat memengaruhi stabilitas kinerja antar-fold.
- Data berasal dari satu misi, sehingga generalisasi terbatas.
- SHAP dan *feature importance* menjelaskan perilaku model, **bukan** hubungan sebab-akibat biologis.

## Tim

Kelompok 3, Pembelajaran Mesin, Kelas A. Dosen pengampu: Muhammad Adrezo, M.Sc.

| Anggota | Peran |
|---|---|
| Nabilah Nur Aisyah Nugroho | `[ ]` |
| `[Nama anggota 2]` | `[ ]` |
| `[Nama anggota 3]` | `[ ]` |
| `[Nama anggota 4]` | `[ ]` |

## Sitasi

Jika memakai kode atau temuan dari repositori ini, mohon sitasi:

```bibtex
@misc{inspiration4_microbiome_ml,
  title  = {Analisis Pergeseran Mikrobioma Awak dan Kapsul Misi Inspiration4
            Berdasarkan Fase Misi Menggunakan Machine Learning yang Dapat Diinterpretasi},
  author = {Nugroho, Nabilah Nur Aisyah and [Anggota 2] and [Anggota 3] and [Anggota 4]},
  year   = {2026},
  note   = {Proyek UAS Pembelajaran Mesin, UPN "Veteran" Jakarta}
}
```

Daftar referensi lengkap ada di [`references/references.bib`](references/references.bib).

## Lisensi

Kode dan dokumentasi di repositori ini dirilis di bawah [Lisensi MIT](LICENSE). Data OSD-572 dan OSD-573 **bukan** bagian dari lisensi ini dan tetap mengikuti ketentuan penggunaan NASA OSDR.