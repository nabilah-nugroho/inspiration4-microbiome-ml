# Dokumentasi Data

Folder ini berisi data untuk proyek **Inspiration4 Microbiome ML**. Semua analisis memakai data mikrobioma misi Inspiration4 dari NASA Open Science Data Repository (OSDR), yaitu sampel **awak (kru)** dan **lingkungan kapsul**.

## Ringkasan

| | Kru | Kapsul |
|---|---|---|
| Studi OSDR | OSD-572 | OSD-573 |
| Tabel taksonomi mentah | `GLDS-564_GMetagenomics_Metaphlan-taxonomy_GLmetagenomics.tsv` | `GLDS-565_GMetagenomics_Metaphlan-taxonomy_GLmetagenomics.tsv` |
| Metadata studi | `s_OSD-572.txt` | `s_OSD-573.txt` |
| Data untuk pemodelan | `crew_prepared.csv` | `capsule_prepared.csv` |
| Jumlah sampel | 299 | 38 |
| Jumlah fitur (spesies) | 123 | 97 |
| Unit pengelompokan (`subjek`) | 4 awak (C001 sampai C004) | 10 permukaan kapsul |
| Jumlah lokasi | 10 lokasi tubuh | 10 permukaan |
| Kelas `fase` | Pre-flight 113, In-flight 73, Post-flight 113 | Pre-flight 18, In-flight 20 |
| Jenis tugas klasifikasi | 3 kelas | Biner (tidak ada Post-flight) |

> Pemetaan OSD-572 ke kru dan OSD-573 ke kapsul diambil dari isi file metadata (`s_OSD-572.txt` memuat sampel C001 dan seterusnya, `s_OSD-573.txt` memuat permukaan kapsul). Mohon verifikasi nomor akses di halaman studi OSDR sebelum dikutip.

## Struktur folder

```
data/
├── raw/
│   ├── s_OSD-572.txt
│   ├── s_OSD-573.txt
│   ├── GLDS-564_GMetagenomics_Metaphlan-taxonomy_GLmetagenomics.tsv
│   └── GLDS-565_GMetagenomics_Metaphlan-taxonomy_GLmetagenomics.tsv
├── processed/
│   ├── crew_prepared.csv
│   └── capsule_prepared.csv
└── README.md
```

- **`raw/`** berisi file asli dari OSDR. Jangan diubah. Jika ukuran atau kebijakan repositori melarang, cukup simpan di luar Git dan jelaskan cara mengunduhnya di bawah.
- **`processed/`** berisi dua file hasil preprocessing yang dipakai notebook pemodelan. File ini kecil (di bawah 1 MB) sehingga aman di-commit agar eksperimen mudah direproduksi.

## Dari data mentah ke data siap pakai

| Tahap | Kru | Kapsul |
|---|---|---|
| Kolom sampel pada tabel mentah | 329 | 39 |
| Sampel setelah penyaringan | 299 | 38 |
| Baris spesies pada tabel mentah | 953 | 459 |
| Fitur setelah penyaringan | 123 | 97 |

Sampel yang dibuang pada data kru adalah sampel non-awak, misalnya kontrol dan air (contoh: `Communal_AllFlight_H20`). Transformasi yang sudah diterapkan pada file `*_prepared.csv`:

1. Pemilihan tingkat spesies dari keluaran MetaPhlAn.
2. Penyaringan taksa langka. Ambang: `[isi ambang prevalensi atau kelimpahan yang dipakai]`.
3. Penanganan nilai nol dengan pseudocount `[isi nilai]`.
4. Transformasi **centered log-ratio (CLR)** per sampel.

Hasil CLR dapat dikenali dari rata-rata tiap baris sama dengan nol, tidak ada nilai nol, dan ada nilai negatif. **Jangan menerapkan CLR sekali lagi** pada file ini. Standardisasi fitur dilakukan di dalam fold validasi.

## Kamus data

Kedua file memiliki kolom dengan arti yang sama.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `Unnamed: 0` | teks | ID sampel (indeks tersimpan dari pandas). Ubah namanya menjadi `sample_id` saat dimuat. **Bukan fitur.** |
| `subjek` | teks | Kru: ID awak (`C001` sampai `C004`). Kapsul: nama permukaan, sama persis dengan `lokasi`. Dipakai sebagai **kelompok** pada grouped CV. **Bukan fitur.** |
| `lokasi` | teks | Lokasi tubuh (kru) atau permukaan kapsul. **Bukan fitur.** |
| `fase` | teks | **Label target.** `Pre-flight`, `In-flight`, `Post-flight` (kapsul hanya dua yang pertama). |
| `waktu` | teks | Titik waktu pengambilan sampel. **Bukan fitur** (lihat peringatan di bawah). |
| `s__...` | desimal | Kelimpahan spesies hasil CLR. Inilah **fitur** model. Kru 123 kolom, kapsul 97 kolom. |

### Format `sample_id` kru

Contoh: `C001_FD2_ARM` = subjek `C001`, kode waktu `FD2`, kode lokasi `ARM`.

| Kode waktu | `waktu` | `fase` |
|---|---|---|
| `L-92`, `L-44`, `L-3` | Launch minus 92, 44, 3 | Pre-flight |
| `FD2`, `FD3` | Launch plus 2, Launch plus 3 | In-flight |
| `R+1`, `R+45`, `R+82` | Return plus 1, 45, 82 | Post-flight |

| Kode lokasi | `lokasi` |
|---|---|
| `ARM` | Volar Forearm |
| `EAR` | Post-Auricular |
| `GLU` | Gluteal Crease |
| `NAC` | Nasal |
| `NAP` | Occiput |
| `ORC` | Oral |
| `PIT` | Axillary Vault |
| `TZO` | Glabella |
| `UMB` | Umbilicus |
| `WEB` | Toe Web Space |

### Format `sample_id` kapsul

Contoh: `I4_Capsule_FD2_0`. Bagian terakhir adalah nomor urut sampel. Nama permukaan ada pada kolom `lokasi`. Pada tabel mentah, sampel pra-penerbangan memakai penamaan `LM44` dan `LM92`, sedangkan pada file siap pakai menjadi `L-44` dan `L-92`. Perbedaan ini hanya soal penulisan.

Permukaan kapsul: Commode Panel, Control Touch Screen - Left, Control Touch Screen - Right, Execute Button, G-Meter Button, Lid of Waste Locker, Open Air Control, Seat 2, Side Hatch Mobility Aid, Viewing Dome.

## Peringatan penting saat memakai data

1. **Jangan masukkan `waktu` sebagai fitur.** Titik waktu menentukan `fase` secara sempurna (misalnya `Launch minus 3` selalu Pre-flight), sehingga akurasi akan palsu mendekati 100%. Hal yang sama berlaku untuk `subjek`, `lokasi`, dan `sample_id`.
2. **Gunakan grouped CV.** Kru: kelompok = `subjek` (hanya 4 fold, laporkan skor per fold). Kapsul: kelompok = `subjek` (nama permukaan, 10 fold). Jangan memakai pemisahan acak.
3. **Kapsul hanya dua fase.** Modelnya biner. Untuk membandingkan awak dan kapsul (RQ4), batasi data kru ke Pre-flight dan In-flight.
4. **Kapsul sangat kecil** (38 sampel, 97 fitur, 2 sampai 4 sampel per permukaan). Hasilnya eksploratif.
5. **Lokasi tubuh adalah pengacau kuat.** Mikrobioma mulut sangat berbeda dari kulit. Laporkan juga kinerja per lokasi sebagai analisis sensitivitas.
6. **Fitur kru dan kapsul tidak sama.** Hanya 67 spesies yang muncul di kedua file (56 hanya di kru, 30 hanya di kapsul). Untuk membandingkan kontribusi fitur antar-kelompok, pakai 67 spesies bersama.
7. **Kelas kru tidak seimbang** (In-flight 73 vs 113 pada dua fase lainnya). Gunakan macro-F1 dan akurasi seimbang.

## Contoh memuat data

```python
import pandas as pd

crew = pd.read_csv("data/processed/crew_prepared.csv").rename(columns={"Unnamed: 0": "sample_id"})
capsule = pd.read_csv("data/processed/capsule_prepared.csv").rename(columns={"Unnamed: 0": "sample_id"})

META = ["sample_id", "subjek", "lokasi", "fase", "waktu"]

def split_xy(df):
    features = [c for c in df.columns if c.startswith("s__")]
    return df[features], df["fase"], df["subjek"]   # X, y, groups

X_crew, y_crew, g_crew = split_xy(crew)            # 299 x 123, 3 kelas, 4 kelompok
X_cap, y_cap, g_cap = split_xy(capsule)            # 38 x 97, 2 kelas, 10 kelompok
```

Gunakan `LeaveOneGroupOut` atau `GroupKFold` dari scikit-learn dengan `groups=g_crew` dan `groups=g_cap`.

## Sumber dan sitasi

Data berasal dari NASA Open Science Data Repository (https://osdr.nasa.gov) studi **OSD-572** dan **OSD-573**. Tabel taksonomi dihasilkan dari pipeline metagenomik MetaPhlAn yang disediakan OSDR (`GLDS-564` dan `GLDS-565`). Saat memakai data ini, sitasi studi OSDR terkait dan publikasi misi Inspiration4 sesuai ketentuan penggunaan data NASA OSDR. Detail sitasi: `[isi setelah diverifikasi di halaman studi]`. yapsyapsyapsyapsyapssyapssss