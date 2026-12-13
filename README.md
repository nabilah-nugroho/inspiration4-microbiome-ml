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

