# 📰 Klasifikasi Teks Berita Bahasa Indonesia dengan Text Augmentation
### Penanganan Imbalanced Data menggunakan Synonym Replacement & Back Translation
### Tugas Besar — Mata Kuliah Pengolahan Bahasa Alami (NLP)

---

## 📌 Deskripsi Singkat

Project ini mengimplementasikan **klasifikasi teks berita berbahasa Indonesia** menggunakan **Support Vector Machine (LinearSVC)** dengan fokus penelitian pada **penanganan data yang tidak seimbang (imbalanced data)** melalui teknik **Text Augmentation**.

Project ini disesuaikan dengan metodologi pada jurnal referensi:
> *"Penerapan Text Augmentation untuk Penanganan Ketidakseimbangan Data pada Klasifikasi Teks Berbahasa Indonesia"* — Iftitah & Lya, Jurnal Teknologi Informasi dan Ilmu Komputer (JTIIK), Vol. 10, No. 6, Desember 2023.

**Fokus Penelitian:** Membuktikan bahwa teknik augmentasi teks (terutama Back Translation) mampu meningkatkan F1-Score pada kelas minoritas dalam kondisi dataset imbalanced.

---

## 📁 Struktur Folder

```
Tubes_klasifikasi/
│
├── 📓 klasifikasi_berita_nlp.ipynb     ← Notebook utama (semua kode di sini)
│
├── 📁 data.csv/                        ← Dataset & Jurnal Referensi
│   ├── data.csv                        ← 32.735 artikel (Tempo, Okezone, Suara,
│   │                                        CNN, CNBC, Kumparan, JawaPos) — 703 MB
│   └── JurnalBerita.pdf                ← Jurnal referensi metodologi
│
├── 📁 output/                          ← Hasil output setelah notebook dijalankan
│   ├── 01_distribusi_dataset.png       ← Grafik distribusi per kategori (imbalanced)
│   ├── 02_wordcloud_kategori.png       ← WordCloud per kategori berita
│   ├── 03_confusion_matrix_scenarios.png ← Confusion matrix 3 skenario augmentasi
│   ├── 04_perbandingan_f1_minoritas.png  ← Grafik perbandingan F1-Score kelas minoritas
│   ├── 05_top_fitur_per_kategori.png   ← Kata paling diskriminatif per kategori
│   └── model_klasifikasi_berita.pkl    ← Model tersimpan (model terbaik dari augmentasi)
│
└── 📄 README.md                        ← File ini
```

---

## 🗂️ Dataset

| Info | Detail |
|---|---|
| **Sumber** | Multi-portal: Tempo, Okezone, Suara, CNN Indonesia, CNBC Indonesia, Kumparan, Jawa Pos |
| **Jumlah Artikel (Raw)** | 32.735 artikel |
| **Kolom Utama** | `title`, `summary`, `content`, `url`, `source` |
| **Kategori Label** | Diekstrak otomatis dari URL (nasional, ekonomi, olahraga, hiburan) |
| **Ukuran File** | 703 MB (CSV) |

### 📊 Skenario Imbalanced (sesuai jurnal, rasio ~1:5)

| Kategori | Jumlah Data | Status |
|---|---|---|
| nasional | 1.500 | Mayoritas (dibatasi) |
| ekonomi | 1.500 | Mayoritas (dibatasi) |
| olahraga | ~412 | **Minoritas (dibiarkan utuh)** |
| hiburan | ~312 | **Minoritas (dibiarkan utuh)** |
| **Total** | **~3.724** | Rasio ≈ 1:5 |

### 💡 Cara Pelabelan Otomatis
Karena dataset tidak memiliki kolom kategori, label diekstrak dari **struktur URL** tiap portal:
- `nasional.tempo.co` → **nasional**
- `economy.okezone.com` → **ekonomi**
- `sports.okezone.com` → **olahraga**
- `kumparanhits.kumparan.com` → **hiburan**

---

## 🔬 Metode & Pipeline

```
Raw Dataset (32.735 artikel)
        │
        ▼
Ekstraksi Label dari URL
        │
        ▼
Filter Kategori (≥ 300 artikel) + IMBALANCED Sampling
  nasional & ekonomi → max 1.500 | olahraga & hiburan → semua (~300-400)
        │
        ▼
EDA: Visualisasi distribusi imbalanced
        │
        ▼
Pembangunan Fitur Teks:
  title × 2 + summary + content[:300]
        │
        ▼
Preprocessing (case folding → cleaning → stopword removal → stemming)
        │
        ▼
SPLIT: 80% Train | 20% Test (stratified)
        │
        ├── [Text Augmentation — HANYA pada Train Set, kelas minoritas]
        │       ├── Synonym Replacement (kamus sinonim berita statis)
        │       └── Back Translation (ID → EN → ID via Google Translate API)
        │
        ▼
TF-IDF Vectorizer (30.000 fitur, unigram+bigram, fit pada Train Baseline)
        │
        ▼
Training & Evaluasi LinearSVC pada 3 Skenario:
  ├── Skenario 1 (Baseline)           → F1 minoritas terkecil
  ├── Skenario 2 (Synonym)            → F1 minoritas meningkat
  └── Skenario 3 (Back Translation)   → F1 minoritas meningkat paling tinggi ✅
```

---

## ⚙️ Instalasi & Persiapan

### 1. Install dependencies
```bash
pip install scikit-learn pandas numpy matplotlib seaborn wordcloud PySastrawi deep-translator tqdm jupyter
```

### 2. Jalankan Jupyter Notebook
```bash
jupyter notebook klasifikasi_berita_nlp.ipynb
```

### 3. Urutan eksekusi
Jalankan semua cell dari atas ke bawah (**Run All**).
> **Perhatian:** Saat cell Back Translation berjalan, pastikan **koneksi internet stabil**. Proses ini akan memanggil API Google Translate untuk setiap teks minoritas (~400-600 request) dan memerlukan waktu 3-10 menit.

---

## 🚀 Bagian-Bagian Notebook

| Bagian | Keterangan |
|---|---|
| **1. Setup & Instalasi** | Install & import semua library (termasuk `deep-translator`, `tqdm`) |
| **2. Load Dataset** | Baca CSV 703 MB, ekstrak label dari URL |
| **3. Filter & Imbalanced Sampling** | Buat rasio imbalanced 1:5 sesuai jurnal |
| **4. EDA & Visualisasi** | Konfirmasi distribusi imbalanced secara visual |
| **5. Preprocessing** | Bangun fitur gabungan, case fold, cleaning, stopword, stemming |
| **6. Text Augmentation** | Definisikan & terapkan Synonym + Back Translation pada train minoritas |
| **7. TF-IDF & Encoding** | Ekstraksi fitur 30k dimensi, encode label |
| **8. Training 3 Skenario** | Latih LinearSVC pada Baseline, Synonym, Back Translation |
| **9. Evaluasi & Visualisasi** | Comparison report, confusion matrix, bar chart F1 minoritas |
| **10. Top Fitur TF-IDF** | Analisis kata paling diskriminatif per kategori |
| **11. Prediksi & Simpan** | Prediksi berita baru, simpan model terbaik ke pickle |

---

## 📊 Hasil Evaluasi (Diharapkan)

Berdasarkan temuan jurnal referensi, diharapkan hasil berikut pada kelas minoritas:

| Skenario | F1 Olahraga | F1 Hiburan | Keterangan |
|---|---|---|---|
| Baseline (Imbalanced) | Rendah | Rendah | Model bias ke mayoritas |
| + Synonym Replacement | Meningkat | Meningkat | +4-5% dari baseline |
| **+ Back Translation** | **Tertinggi** | **Tertinggi** | **+7-8% dari baseline** ✅ |

---

## 📚 Referensi

- **Jurnal Utama:** Iftitah & Lya (2023). *Penerapan Text Augmentation untuk Penanganan Ketidakseimbangan Data pada Klasifikasi Teks Berbahasa Indonesia.* JTIIK Vol. 10, No. 6, hlm. 1329-1340. [`data.csv/JurnalBerita.pdf`]
- PySastrawi (Stemmer Bahasa Indonesia): https://github.com/har07/PySastrawi
- deep-translator (Google Translate API wrapper): https://github.com/nidhaloff/deep-translator
- Scikit-learn Documentation: https://scikit-learn.org
- Dataset: `data.csv/data.csv` (Multi-Source Indonesian News — 7 portal berita Indonesia)

---

*Tugas Besar Mata Kuliah Pengolahan Bahasa Alami (NLP) — 2026*
