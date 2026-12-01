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

| Item | Keterangan |
|---|---|
| Sumber | NASA Open Science Data Repository (OSDR) |
| Nomor akses | **OSD-572** |
| Metadata utama | `Sample_ID`, fase penerbangan, lokasi tubuh atau permukaan kapsul |
| Jumlah sampel | `[ ]` |
| Jumlah subjek awak | `[ ]` |
| Jumlah fitur (taksa) | `[ ]` |

Data mentah **tidak** disimpan di repositori ini. Unduh dari halaman studi OSD-572 di OSDR, lalu letakkan di `data/raw/`. Lihat [`data/README.md`](data/README.md) untuk kamus data dan instruksi unduh.

## Struktur Repositori

```
inspiration4-microbiome-ml/
│
├── README.md
├── requirements.txt
├── .gitignore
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

1. **Akuisisi dan audit data.** Unduh OSD-572, gabungkan tabel kelimpahan dengan metadata, periksa nilai hilang, nol, dan distribusi kelas.
2. **Preprocessing.** Penanganan nilai nol (pseudocount), penyaringan taksa berprevalensi rendah, transformasi *centered log-ratio* (CLR) untuk data komposisional, standardisasi fitur.
3. **EDA dan analisis pergeseran.** Keragaman alfa dan beta, PCA/PCoA untuk visualisasi, PERMANOVA, dan uji diferensial kelimpahan (misalnya ANCOM-BC).
4. **Pemodelan.** Tiga algoritma dengan satu *baseline*:
   - Dummy classifier (baseline)
   - Regresi logistik (L2 atau elastic net)
   - Support Vector Machine (kernel linear dan RBF)
   - XGBoost
5. **Validasi.** *Grouped cross-validation* berbasis subjek (misalnya *leave-one-subject-out*) dan *nested cross-validation* untuk tuning hiperparameter. Seleksi fitur dan PCA dijalankan **di dalam fold** untuk mencegah kebocoran data. Sampel awak dan kapsul dimodelkan secara terpisah.
6. **Evaluasi.** Macro-F1 dan akurasi seimbang sebagai metrik utama, ditambah presisi, recall, matriks konfusi, ROC-AUC bila sesuai, selang kepercayaan bootstrap, dan uji permutasi.
7. **Interpretasi.** SHAP pada model terbaik, lalu triangulasi dengan hasil uji diferensial kelimpahan.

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

| Model | Macro-F1 | Akurasi seimbang | Presisi | Recall |
|---|---|---|---|---|
| Dummy | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| Regresi logistik | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| SVM | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| XGBoost | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

Naskah lengkap: [`reports/manuscript.md`](reports/manuscript.md).

## Keterbatasan

- Jumlah subjek awak sangat terbatas, sehingga temuan bersifat **eksploratif**.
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

`[Pilih lisensi, misalnya MIT untuk kode]`. Data OSD-572 mengikuti ketentuan penggunaan NASA OSDR.