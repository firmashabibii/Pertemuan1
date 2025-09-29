
# TRPL AI Capstone — Week 1

## Judul Proyek
**Klasifikasi Cepat Daerah Prioritas Intervensi Melek Huruf di Indonesia.**
*Satu kalimat elevator pitch tentang manfaat untuk pengguna/bisnis.*

---

## Problem Statement
Indonesia memiliki disparitas Angka Melek Huruf (AMH) yang signifikan antar provinsi. Data yang tersedia (AMH 2015) tidak langsung memberikan rekomendasi tindakan. Proyek ini bertujuan **mengategorikan provinsi** menjadi kelompok 'Rendah' (di bawah median nasional) dan 'Tinggi' (di atas median nasional) untuk memungkinkan **alokasi sumber daya dan program intervensi literasi yang lebih tepat sasaran**. Pengguna target: Perencana Kebijakan di Kementerian Pendidikan atau Dinas Daerah.
*Deskripsikan masalah, konteks lokal, pengguna target, dan nilai.*

---

## Scope
*Lingkup proyek ini sederhana karena data yang digunakan minimal (satu fitur).*
- **In-scope:** Pemuatan dan *cleaning* data, EDA dasar, Pembuatan variabel target biner (0/1), Pelatihan Model Klasifikasi Baseline (Logistic Regression), dan Evaluasi model.
- **Out-of-scope:** *Forecasting* nilai AMH di masa depan, penggunaan fitur eksternal tambahan (misalnya, anggaran pendidikan/infrastruktur), *Deployment* model di lingkungan produksi.
*In-scope: ... Out-of-scope: ...*

---

## Metrik & Target
- **Klasifikasi:** F1-Score (Macro Average)
- **Target Awal F1-Score:** 0.80 (Target awal cukup tinggi karena ini adalah klasifikasi biner dari data tunggal yang terbagi rata).
- **Latensi p95 (ms):** N/A (Tidak Relevan untuk model *baseline* sederhana).
- **Biaya per 1k request:** N/A (Tidak Relevan).
*Klasifikasi: Accuracy/Precision/Recall/F1 (target awal?)*

---

## Data
- **Sumber:** Data publik Badan Pusat Statistik (BPS) 2015 - Angka Melek Huruf (AMH) Indonesia.
- **Fitur:** 2 Kolom (`Provinsi`, `persentase`).
- **Catatan PII:** Minim (data bersifat agregat di tingkat provinsi), tidak mengandung *Personally Identifiable Information* (PII) atau informasi pribadi.
*Sumber: ... (lisensi, privasi)*

---

## Arsitektur Ringkas
![diagram](docs/arsitektur.png)
*Diagram akan menunjukkan alur sederhana: Data $ightarrow$ Preprocessing/Scaling $ightarrow$ Model LogReg $ightarrow$ Prediksi/Laporan.*

---

## Roadmap (Mingguan)
- M1: Definisi masalah, metrik, *setting* repo, *Initial* EDA & Data Loading.
- M2: Pembuatan variabel target biner, Pelatihan model *baseline* (Logistic Regression), dan Laporan Metrik Awal.
- M3: *Iterasi model* (misalnya, mencoba Decision Tree atau SVM), *Feature Engineering* sederhana (jika data eksternal ditambahkan), dan Finalisasi Laporan.
- M4: ...
*Roadmap (Mingguan)*

---

## Etika & Privasi (Risiko & Mitigasi)
- **Risiko:** Risiko utama adalah *Bias Label*—karena kita membagi data berdasarkan median sampel kecil, kategorisasi dapat bias terhadap kondisi saat ini.
- **Mitigasi:** Hasil klasifikasi harus **diinterpretasikan dengan hati-hati** dan divalidasi dengan data sosio-ekonomi lain sebelum dijadikan dasar intervensi kebijakan. Tidak ada risiko kebocoran PII.
*Risiko: bias label, kebocoran PII, hallucination*
