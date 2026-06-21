# Laporan Presentasi - Bagian 3 (Slide 17 - 24)
**Fokus Materi:** Hasil Evaluasi, Analisis Visual, dan Kesimpulan

## Daftar Slide & Pemetaan Cell di Project (Jupyter Notebook)

| Slide | Topik Slide | Lokasi Cell di Notebook |
|---|---|---|
| **Slide 17** | Tabel Perbandingan Hasil Evaluasi | Cell 15 (Code) - Classification Report Text |
| **Slide 18** | Grafik Perbandingan Metrik Evaluasi | Cell 15 (Code) - Plot Bar F1-Score |
| **Slide 19** | Analisis Kemenangan Model LinearSVC | Cell 15 (Markdown) - Analisis SVM |
| **Slide 20** | Analisis Kesalahan (Confusion Matrix) | Cell 15 (Code) - Confusion Matrix Subplots |
| **Slide 21** | Analisis Fitur Kata Dominan per Kategori | Cell 15 (Code) - Ekstraksi `coef_` SVM & WordCloud |
| **Slide 22** | Kesimpulan Proyek Penelitian | Cell 18 (Markdown) - Conclusion |
| **Slide 23** | Saran & Rencana Lanjutan | Cell 18 (Markdown) - Future Work |
| **Slide 24** | Penutup (Sekian & Terima Kasih) | Akhir Presentasi |

---

## Penjelasan Detail Materi (Untuk Pembicara Bagian 3)

### 1. Pemaparan Hasil Kinerja Model (Slide 17-18)
**Penjelasan Proyek/Kode:** Metrik evaluasi dihasilkan pada Cell 15 setelah proses training SVM selesai. Plot grafik metrik F1-score yang ada di slide dihasilkan langsung dari *matplotlib* di notebook.
**Penjelasan:** Pada bagian ini, bacakan hasil tabel secara garis besar. Soroti secara spesifik pada **Kategori Minoritas (Olahraga dan Hiburan)**. Jelaskan grafik batang di Slide 18 yang menunjukkan bahwa dari *Baseline* (tanpa augmentasi) ke *Back Translation*, terjadi lompatan peningkatan metrik F1-Score yang tajam untuk berita Hiburan (meningkat lebih dari 5%) dan Olahraga. Ini adalah bukti utama bahwa proyek kita sukses!

### 2. Mengapa SVM? & Confusion Matrix (Slide 19-20)
**Penjelasan Proyek/Kode:** Plot Confusion Matrix pada Cell 15 (yang sudah disinkronkan) menggunakan parameter hasil uji tes untuk setiap skenario.
**Penjelasan:** 
- Berikan argumen mengapa SVM sangat cocok: teks memiliki 30.000 fitur (sangat tinggi tapi *sparse*/jarang). LinearSVC didesain khusus untuk menemukan batas pemisah (*hyperplane*) yang paling optimal pada dimensi sebanyak ini dengan waktu training yang sangat cepat.
- **Confusion Matrix:** Jelaskan bahwa warna gelap pada diagonal utama berarti prediksi benar. Pada Skenario 1 (Baseline), model banyak salah menebak berita Hiburan sebagai berita Nasional. Namun, pada Skenario 3 (Back Translation), kesalahan tebakan itu berkurang drastis karena kelas minoritas mendapat "suplemen" data dari terjemahan.

### 3. Analisis Kata Kunci & WordCloud (Slide 21)
**Penjelasan Proyek/Kode:** Notebook mengekstrak atribut `coef_` dari model SVM (Cell 15) untuk mengetahui kata mana yang memberikan bobot positif tertinggi untuk setiap kategori, dan digabungkan dengan visualisasi *WordCloud*.
**Penjelasan:** Tunjukkan kepada *audience* apa isi dari fitur 30.000 kata tadi. Terbukti bahwa proses preprocessing TF-IDF kita sangat sukses, karena kata dominan yang membedakan kelas Olahraga murni berisi: "menang, timnas, skor". Kelas Ekonomi berisi: "saham, rupiah". Model berhasil mempelajari pola leksikal berita dengan sangat cerdas.

### 4. Kesimpulan & Penutup (Slide 22-24)
**Penjelasan:** Tarik 3 kesimpulan utama untuk menutup presentasi:
1. Skema pelabelan URL berhasil mempercepat proses akuisisi dataset tanpa anotas manual.
2. Pipeline PySastrawi + TF-IDF mereduksi noise bahasa Indonesia dengan optimal.
3. Metode Augmentasi (khususnya *Back Translation*) sukses memecahkan masalah *imbalanced data* dengan menaikkan F1-score kelas minoritas.
Sebutkan rencana masa depan (Slide 23) dengan melempar ide tentang penggunaan model modern seperti IndoBERT atau deployment sebagai API. Tutup presentasi dan buka sesi tanya jawab.
