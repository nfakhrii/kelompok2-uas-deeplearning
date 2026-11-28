# Klasifikasi Judul Berita Clickbait Bahasa Indonesia

**Kelompok 2 — Ujian Akhir Semester — Deep Learning**  
Program Studi Teknik Informatika, Universitas Palangka Raya.

## Anggota Kelompok 2

- Ary Sigit Julian (NIM 2330105030001)
- Febrian Nur Hidayat (NIM 2330105030026)
- Naufal Fakhri (NIM 2330105030011)
- Raydamar Rizkyaka Riyadi (NIM 2330205030035)
- Rinaldi Rizwar (NIM 2330205030036)

## Deskripsi

Proyek ini mengembangkan sistem klasifikasi judul berita clickbait berbahasa Indonesia menggunakan dataset CLICK-ID, subset All-Agree.

Pengembangan dilakukan dalam dua tahap:

- **UTS:** Pengembangan model baseline Logistic Regression, Naive Bayes, dan Multilayer Perceptron (MLP) menggunakan TF-IDF.
- **UAS:** Pengembangan model sekuensial LSTM dengan pretrained word embedding FastText.

Model utama UAS dipilih berdasarkan hasil hyperparameter tuning menggunakan Optuna tahap kedua, dengan Validation F1 Macro sebesar **91,59%**.

## Dataset

Dataset yang digunakan adalah CLICK-ID (William & Sari, 2020), dengan subset All-Agree untuk klasifikasi judul berita berbahasa Indonesia.

Dataset memiliki dua kelas klasifikasi:
- Clickbait
- Non-clickbait

Dataset utama dan hasil preprocessing tersedia dalam direktori `data/`.

## Metode

Tahapan pengembangan model meliputi:

- Preprocessing dan tokenisasi judul berita.
- Representasi kata menggunakan pretrained word embedding FastText.
- Pemodelan urutan token menggunakan LSTM.
- Hyperparameter tuning menggunakan Optuna.
- Early Stopping dan ReduceLROnPlateau.
- Studi ablasi untuk mengevaluasi kontribusi komponen model.
- Interpretabilitas berbasis Leave-One-Token-Out (LOTO).
- Pengembangan aplikasi demo menggunakan Gradio.

## Hasil Eksperimen

### Hasil Optimasi Model UAS

Berdasarkan hasil hyperparameter tuning Optuna tahap kedua, diperoleh perbandingan Validation F1 Macro sebagai berikut:

| Model | F1 Macro |
|---|---:|
| LSTM + FastText | **91,59%** |
| LSTM + Word2Vec | 91,41% |
| BiLSTM + Word2Vec + Additive Attention | 91,16% |

LSTM + FastText dipilih sebagai model utama UAS berdasarkan hasil optimasi tersebut.

### Evaluasi Final Model UAS

Hasil evaluasi model LSTM + FastText pada data test:

| Metrik | Hasil |
|---|---:|
| Accuracy | 92,79% |
| Precision Clickbait | 91,78% |
| Recall Clickbait | 89,29% |
| F1 Clickbait | 90,52% |
| F1 Macro | **92,35%** |

Model mencapai performa terbaik pada epoch ke-27 dari total 32 epoch pelatihan.

## Struktur Repositori

```text
repository_uas_eeplearning/
├── data/           # Dataset utama dan hasil preprocessing
├── models/         # Model terlatih dan artefak preprocessing
├── notebooks/      # Notebook eksperimen UAS
├── reports/
│   ├── hasil_output_kode_colab/
│   │   ├── optuna_stage1/
│   │   ├── optuna_stage2/
│   │   └── hasil evaluasi dan visualisasi
│   └── laporan_poster_videoDemo_formPeerReview/
│       └── Laporan, poster, peer review, dan video demo
├── src/
│   └── app.py      # Aplikasi demo Gradio
├── README.md
├── requirements.txt
└── Lampiran_Link_Penting.txt
```

## Instalasi

Pastikan Python dan pip sudah terpasang pada lingkungan pengembangan.

Instal seluruh dependensi yang diperlukan menggunakan perintah:

```bash
pip install -r requirements.txt
```

## Menjalankan Demo Aplikasi

Pastikan seluruh dependensi dan artefak model yang diperlukan sudah tersedia.

Jalankan aplikasi dari direktori utama repository:

```bash
python src/app.py
```

Aplikasi menggunakan Gradio sebagai antarmuka untuk melakukan klasifikasi judul berita clickbait berbahasa Indonesia.

## Artefak Model

Direktori `models/` menyimpan model terlatih dan komponen pendukung:

- `lstm_fasttext_best.keras`: Model utama UAS, yaitu LSTM + FastText.
- `mlp_model_uts.keras`: Model baseline MLP dari UTS.
- `fasttext_clickid.model`: Model pretrained FastText.
- `embedding_matrix_ft.npy`: Matriks embedding FastText yang digunakan dalam model LSTM.
- `seq_tokenizer.pkl`: Tokenizer untuk mengubah teks menjadi urutan token.
- `tfidf_vectorizer.pkl`: TF-IDF vectorizer untuk preprocessing model baseline UTS.

## Interpretabilitas Model

Interpretabilitas model utama LSTM + FastText dilakukan menggunakan pendekatan **Leave-One-Token-Out (LOTO)**.

Pendekatan ini mengukur perubahan probabilitas klasifikasi ketika satu token dihapus dari judul berita. Nilai perubahan tersebut digunakan untuk mengidentifikasi pengaruh token terhadap prediksi model, bukan sebagai bobot Attention.

Selain itu, visualisasi Attention Heatmap menggunakan model pendukung BiLSTM + Word2Vec + Additive Attention untuk memperlihatkan distribusi bobot perhatian pada token.

## Dokumentasi dan Luaran

Hasil eksperimen dan dokumentasi proyek tersedia dalam direktori `reports/`, meliputi:

- Hasil hyperparameter tuning Optuna tahap 1 dan tahap 2.
- Evaluasi dan perbandingan model UTS dan UAS.
- Hasil studi ablasi.
- Analisis kesalahan prediksi.
- Visualisasi interpretabilitas LOTO dan Attention Heatmap.
- Laporan akhir dalam format artikel ilmiah.
- Poster ilmiah.
- Form pembagian peran dan peer review.
- Video demonstrasi aplikasi.