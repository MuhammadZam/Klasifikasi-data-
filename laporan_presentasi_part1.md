# Laporan Presentasi - Bagian 1 (Slide 1 - 8)
**Fokus Materi:** Pendahuluan, Latar Belakang Masalah, dan Akuisisi Dataset

## Daftar Slide & Pemetaan Cell di Project (Jupyter Notebook)

| Slide | Topik Slide | Lokasi Cell di Notebook |
|---|---|---|
| **Slide 1** | Judul Presentasi & Identitas Kelompok | Cell 1 (Markdown) - Judul Proyek |
| **Slide 2** | Struktur Materi (Agenda) | Cell 1 (Markdown) - Alur Notebook |
| **Slide 3** | Latar Belakang (Pertumbuhan Informasi) | Cell 1 (Markdown) - Latar Belakang |
| **Slide 4** | Masalah Utama (Ketiadaan Label & Karakteristik Teks) | Cell 1 (Markdown) - Problem Statement |
| **Slide 5** | Rumusan Masalah & Batasan Penelitian | Cell 1 (Markdown) - Rumusan & Batasan |
| **Slide 6** | Tujuan & Target Penelitian | Cell 1 (Markdown) - Target Capaian |
| **Slide 7** | Sumber Data Multi-Portal Berita | Cell 5 (Code) - Load Dataset CSV |
| **Slide 8** | Skema Pelabelan Otomatis (URL-based) | Cell 6 (Code) - Ekstraksi Label URL |

---

## Penjelasan Detail Materi (Untuk Pembicara Bagian 1)

### 1. Pembukaan & Pengenalan (Slide 1-2)
**Penjelasan:** Pada bagian ini, Anda akan membuka presentasi dengan memperkenalkan topik utama yaitu "Klasifikasi Teks Berita Berbahasa Indonesia". Tekankan bahwa nilai jual dari proyek ini adalah bagaimana kita menangani *Imbalanced Data* (data yang tidak seimbang) menggunakan metode augmentasi teks. Sebutkan secara singkat 4 agenda utama yang akan dibahas oleh tim.

### 2. Latar Belakang & Masalah (Slide 3-6)
**Penjelasan:** 
- **Mengapa proyek ini penting?** Portal berita memproduksi ribuan artikel setiap hari. Melakukan kategorisasi manual (apakah ini berita politik, ekonomi, olahraga, dll) sangat memakan waktu dan biaya. 
- **Masalah Utama:** Kita mengambil data mentah dari internet yang tidak punya label kategori. Selain itu, bahasa Indonesia punya struktur kata yang kompleks (imbuhan) yang butuh perlakuan khusus. 
- **Batasan Proyek:** Jelaskan bahwa kita hanya fokus pada 7 portal berita besar dan mengerucutkan masalah ke 4 kategori utama (Nasional, Ekonomi, Olahraga, Hiburan). Kondisi datanya kita kondisikan menjadi rasio 1:5 (Imbalanced) agar menyerupai kondisi nyata di mana berita Nasional jauh lebih banyak dari berita Hiburan.

### 3. Penjelasan Dataset (Slide 7-8)
**Penjelasan Proyek/Kode:** 
Di dalam *notebook* (Cell 5), kita me-*load* dataset yang berisi ±32.735 artikel. Karena tidak ada label kategori, kita menggunakan teknik **URL-based Labeling** (seperti yang ditunjukkan di fungsi `get_category_from_url` pada Cell 6).
- **Cara kerjanya:** Jika URL dari *Tempo* mengandung `bisnis.tempo.co`, maka skrip otomatis melabelinya sebagai "Ekonomi". Jika `sports.okezone.com`, dilabeli "Olahraga".
- **Insight yang disampaikan:** Teknik pelabelan dari URL ini sangat efisien dan akurat karena 100% konsisten dengan aturan portal berita tersebut, sehingga kita tidak perlu melabeli puluhan ribu berita secara manual satu per satu.
