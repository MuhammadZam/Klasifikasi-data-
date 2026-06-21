# Laporan Presentasi - Bagian 2 (Slide 9 - 16)
**Fokus Materi:** Eksplorasi Data, Preprocessing NLP, TF-IDF, dan Skenario Augmentasi

## Daftar Slide & Pemetaan Cell di Project (Jupyter Notebook)

| Slide | Topik Slide | Lokasi Cell di Notebook |
|---|---|---|
| **Slide 9** | Distribusi Dataset & Sampling Imbalanced | Cell 7 & 9 (Code) - Filter Kategori & Plot |
| **Slide 10** | Konsep Teks Preprocessing | Cell 11 (Markdown) - Tahapan Preprocessing |
| **Slide 11** | Text Augmentation (Synonym & Back Translation) | Cell 12 (Markdown) - Teori Augmentasi |
| **Slide 12** | Implementasi Text Augmentation | Cell 12 (Code) - Modul Penerjemah & Sinonim |
| **Slide 13** | Text Preprocessing: Cleaning & Stopwords | Cell 11 (Code) - RegEx & Stopword Removal |
| **Slide 14** | Stemming Teks (Library PySastrawi) | Cell 11 (Code) - Sastrawi StemmerFactory |
| **Slide 15** | Ekstraksi Fitur: TF-IDF Vectorizer | Cell 13 (Code) - Sklearn TfidfVectorizer |
| **Slide 16** | Skenario Eksperimen & Algoritma SVM | Cell 14 (Code) - Pembagian 3 Skenario & LinearSVC |

---

## Penjelasan Detail Materi (Untuk Pembicara Bagian 2)

### 1. Eksplorasi Data Imbalanced (Slide 9)
**Penjelasan Proyek/Kode:** Di Cell 7, kode melakukan *sampling* data. Kelas "Nasional" dan "Ekonomi" dibatasi maksimal 1.500 baris. Sementara kelas "Olahraga" dan "Hiburan" dibiarkan utuh di angka sekitar 300 baris. 
**Penjelasan:** Tunjukkan kepada audiens grafik pada slide ini (yang diambil dari plot Cell 9). Jelaskan bahwa grafik dengan jelas memperlihatkan ketimpangan kelas, yang akan menjadi tantangan utama bagi algoritma klasifikasi.

### 2. Konsep Augmentasi Teks (Slide 10-12)
**Penjelasan Proyek/Kode:** Di *notebook*, augmentasi HANYA dilakukan pada data latih (X_train) untuk kelas minoritas agar tidak merusak validitas evaluasi tes. 
**Penjelasan:** Jelaskan dua solusi augmentasi yang kita tawarkan:
- **Synonym Replacement:** Mengganti beberapa kata dalam teks dengan sinonimnya untuk menciptakan kalimat baru yang maknanya sama.
- **Back Translation:** Menerjemahkan bahasa Indonesia ke bahasa Inggris, lalu dikembalikan lagi ke bahasa Indonesia (Id -> En -> Id). Hal ini mengubah struktur kalimat secara natural untuk menambah variasi data latih kelas minoritas.

### 3. Pipeline NLP & TF-IDF (Slide 13-15)
**Penjelasan Proyek/Kode:** Cell 11 mengeksekusi *pipeline* pembersihan teks menggunakan Regular Expression (Regex), menghapus *stopword* (kata hubung tidak penting), dan *Stemming* (mencari kata dasar) menggunakan **PySastrawi**. Setelah bersih, Cell 13 mengubah teks menjadi angka (*vector*) menggunakan algoritma **TF-IDF**.
**Penjelasan:** Jelaskan bahwa teks tidak bisa langsung dimasukkan ke algoritma Machine Learning. Kita harus membersihkannya (*Cleaning*), menghilangkan kata tidak penting (*Stopwords*), dan mengubahnya ke kata dasar (*Stemming*). Kemudian TF-IDF digunakan untuk memberi bobot pada kata-kata yang paling membedakan satu kategori berita dengan kategori lainnya. (Kita membatasi hingga 30.000 fitur kata).

### 4. Setup Skenario & Model (Slide 16)
**Penjelasan Proyek/Kode:** Cell 14 mendefinisikan pembagian variabel untuk eksperimen. Kita menggunakan model `LinearSVC` (Support Vector Machine linier).
**Penjelasan:** Tutup bagian Anda dengan menjelaskan bahwa kita akan menjalankan 3 eksperimen (Skenario Baseline, Skenario Sinonim, dan Skenario Back Translation) menggunakan model Support Vector Machine, yang akan diuji kinerjanya pada slide selanjutnya.
