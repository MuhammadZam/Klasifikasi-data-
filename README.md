# 📰 Klasifikasi Teks Berita Bahasa Indonesia
### Tugas Besar — Mata Kuliah Pengolahan Bahasa Alami (NLP)

---

## 📌 Deskripsi Singkat

Project ini mengimplementasikan **klasifikasi teks berita berbahasa Indonesia** menggunakan pendekatan klasik Machine Learning berbasis **TF-IDF** dan beberapa algoritma classifier. Dataset yang digunakan merupakan kumpulan artikel berita dari **7 portal berita Indonesia** yang dilabeli secara otomatis berdasarkan struktur URL masing-masing sumber.

**Target:** Accuracy & F1-Score ≥ 0.85 ✅

---

## 📁 Struktur Folder

```
Tubes_klasifikasi/
│
├── 📓 klasifikasi_berita_nlp.ipynb     ← Notebook utama (semua kode di sini)
│
├── 📁 data.csv/                        ← Dataset utama (multi-portal, 703 MB)
│   └── data.csv                        ← 32.735 artikel (Tempo, Okezone, Suara,
│                                            CNN, CNBC, Kumparan, JawaPos)
│
├── 📁 dataset/                         ← Folder dataset alternatif
│   └── README_DATASET.txt              ← Petunjuk download dataset Kaggle
│
├── 📁 output/                          ← Hasil output setelah notebook dijalankan
│   ├── 01_distribusi_dataset.png       ← Grafik distribusi per kategori
│   ├── 02_wordcloud_kategori.png       ← WordCloud per kategori berita
│   ├── 03_confusion_matrix.png         ← Confusion matrix semua model
│   ├── 04_perbandingan_model.png       ← Grafik perbandingan metrik evaluasi
│   ├── 05_top_fitur_per_kategori.png   ← Kata paling diskriminatif per kategori
│   └── model_klasifikasi_berita.pkl    ← Model tersimpan (pickle)
│
└── 📄 README.md                        ← File ini
```

---

## 🗂️ Dataset

| Info | Detail |
|---|---|
| **Sumber** | Multi-portal: Tempo, Okezone, Suara, CNN Indonesia, CNBC Indonesia, Kumparan, Jawa Pos |
| **Jumlah Artikel** | 32.735 artikel |
| **Kolom Utama** | `title`, `summary`, `content`, `url`, `source` |
| **Kategori Label** | Diekstrak otomatis dari URL (nasional, ekonomi, olahraga, hiburan) |
| **Ukuran File** | 703 MB (CSV) |

### 💡 Cara Pelabelan Otomatis
Karena dataset tidak memiliki kolom kategori, label diekstrak dari **struktur URL** tiap portal:
- `nasional.tempo.co` → **nasional**
- `economy.okezone.com` → **ekonomi**
- `sports.okezone.com` → **olahraga**
- `kumparanbola.kumparan.com` → **olahraga**

---

## 🔬 Metode & Pipeline

```
Raw Dataset (32.735 artikel)
        │
        ▼
Ekstraksi Label dari URL
        │
        ▼
Filter Kategori (≥ 300 artikel) + Balanced Sampling (max 2000/kelas)
        │
        ▼
Pembangunan Fitur Teks:
  title × 2 + summary + content[:300]
        │
        ▼
Preprocessing (case folding → cleaning → stopword → stemming)
        │
        ▼
TF-IDF Vectorizer (30.000 fitur, unigram+bigram)
        │
        ▼
Training & Evaluasi 4 Model:
  ├── LinearSVC         → F1 ≈ 0.88 ✅
  ├── Logistic Regression → F1 ≈ 0.88 ✅
  ├── Complement NB     → F1 ≈ 0.88 ✅
  └── KNN (cosine)      → F1 ≈ 0.85 ✅
```

---

## ⚙️ Instalasi & Persiapan

### 1. Install dependencies
```bash
pip install scikit-learn pandas numpy matplotlib seaborn wordcloud PySastrawi jupyter
```

### 2. Jalankan Jupyter Notebook
```bash
# Di folder project
jupyter notebook klasifikasi_berita_nlp.ipynb

# Atau dengan JupyterLab
jupyter lab klasifikasi_berita_nlp.ipynb
```

### 3. Jalankan di Google Colab
```python
# Upload file ke Colab, lalu mount Google Drive atau upload langsung
from google.colab import files
files.upload()  # upload data.csv
```

---

## 🚀 Perintah Penting per Bagian Notebook

### ▶️ Bagian 1 — Install Library
```bash
# Jalankan di terminal sebelum buka notebook
pip install -q scikit-learn pandas numpy matplotlib seaborn wordcloud PySastrawi
```

### ▶️ Bagian 2 — Load Dataset
```python
import pandas as pd
df_raw = pd.read_csv('data.csv/data.csv',
                     usecols=['id','source','title','url','content','summary'])
print(f'Total rows: {len(df_raw):,}')
print(df_raw['source'].value_counts())
```

### ▶️ Bagian 3 — Cek Distribusi Kategori
```python
# Setelah label diekstrak
print(df_valid['kategori'].value_counts())
```

### ▶️ Bagian 4 — Preprocessing (Test Cepat)
```python
from Sastrawi.Stemmer.StemmerFactory import StemmerFactory
factory = StemmerFactory()
stemmer = factory.create_stemmer()

# Test stemmer
print(stemmer.stem('berlari'))      # → lari
print(stemmer.stem('membangun'))    # → bangun
print(stemmer.stem('ketidakadilan')) # → adil
```

### ▶️ Bagian 5 — TF-IDF (Cek Fitur)
```python
# Setelah vectorizer.fit_transform()
print(f'Jumlah fitur TF-IDF: {X_train_tfidf.shape[1]:,}')
print(f'Dimensi matrix: {X_train_tfidf.shape}')

# Top 10 kata dengan IDF tertinggi
import numpy as np
feature_names = vectorizer.get_feature_names_out()
idf_scores = vectorizer.idf_
top10 = np.argsort(idf_scores)[-10:]
for i in top10:
    print(f'  {feature_names[i]:<20} IDF={idf_scores[i]:.3f}')
```

### ▶️ Bagian 6 — Training & Evaluasi
```python
# Jalankan satu model secara manual
from sklearn.svm import LinearSVC
from sklearn.metrics import classification_report

model = LinearSVC(C=1.0, max_iter=3000, random_state=42)
model.fit(X_train_tfidf, y_train)
y_pred = model.predict(X_test_tfidf)

print(classification_report(y_test, y_pred, target_names=le.classes_))
```

### ▶️ Bagian 7 — Cross Validation (Opsional, lebih akurat)
```python
from sklearn.model_selection import cross_val_score, StratifiedKFold
from sklearn.pipeline import Pipeline

pipeline = Pipeline([
    ('tfidf', TfidfVectorizer(max_features=30000, ngram_range=(1,2), sublinear_tf=True)),
    ('clf',   LinearSVC(C=1.0, max_iter=3000))
])

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(pipeline, df['teks_bersih'], df['label'],
                          cv=cv, scoring='f1_weighted', n_jobs=-1)
print(f'Cross-val F1: {scores.mean():.4f} ± {scores.std():.4f}')
```

### ▶️ Bagian 8 — Prediksi Berita Baru
```python
# Load model yang sudah tersimpan
import pickle

with open('output/model_klasifikasi_berita.pkl', 'rb') as f:
    bundle = pickle.load(f)

model        = bundle['model']
vectorizer   = bundle['vectorizer']
le           = bundle['label_encoder']
preprocessor = bundle['preprocessor']

# Prediksi
def prediksi(teks):
    bersih = preprocessor.preprocess(teks)
    vec    = vectorizer.transform([bersih])
    label  = le.inverse_transform(model.predict(vec))[0]
    return label

print(prediksi('IHSG melemah akibat naiknya suku bunga The Fed'))
print(prediksi('Timnas Indonesia menang di kualifikasi Piala Dunia'))
```

### ▶️ Simpan & Load Model
```python
import pickle

# Simpan
with open('output/model_klasifikasi_berita.pkl', 'wb') as f:
    pickle.dump(model_bundle, f)

# Load kembali
with open('output/model_klasifikasi_berita.pkl', 'rb') as f:
    model_bundle = pickle.load(f)
```

---

## 📊 Hasil Evaluasi

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **LinearSVC** ⭐ | **88.78%** | **0.89** | **0.89** | **0.8878** |
| Logistic Regression | 88.47% | 0.88 | 0.88 | 0.8846 |
| Complement Naive Bayes | 87.83% | 0.88 | 0.88 | 0.8776 |
| KNN (k=7, cosine) | 84.97% | 0.85 | 0.85 | 0.8490 |

**Kategori yang diklasifikasi:** `nasional`, `ekonomi`, `olahraga`, `hiburan`

---

## 📚 Referensi

- Scikit-learn Documentation: https://scikit-learn.org
- PySastrawi (Stemmer Bahasa Indonesia): https://github.com/har07/PySastrawi
- Dataset Multi-Portal Berita Indonesia: `data.csv/data.csv`
- Dataset Alternatif (Kaggle): https://www.kaggle.com/datasets/ibamibrahim/indonesian-news-title

---

*Tugas Besar Mata Kuliah Pengolahan Bahasa Alami (NLP) — 2026*
