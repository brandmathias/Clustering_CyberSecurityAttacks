# 🛡️ Cybersecurity Attack Clustering — Data Mining Project

Proyek ini merupakan implementasi **clustering pada data serangan siber global** untuk menemukan pola berdasarkan:

- 🌍 Negara terdampak
- 🎯 Target industri
- ⚔️ Tipe serangan
- 🛰️ Sumber serangan
- 💰 Estimasi kerugian finansial

Proyek ini dikembangkan sebagai tugas akhir mata kuliah:

**Data Mining — Semester 6**  
Program Studi **Teknik Informatika — Universitas Sam Ratulangi**

---

## 🎯 Tujuan Proyek

- 🔎 Mengeksplorasi pola distribusi serangan siber global
- 🧩 Mengelompokkan serangan berdasarkan kesamaan karakteristik
- 🧠 Mengimplementasikan teknik **unsupervised learning (clustering)**
- 📊 Menyajikan insight analitik berbasis data
- 🎓 Mengaplikasikan metodologi proses data mining secara lengkap

Ruang lingkup dan tahapan pengerjaan mengikuti panduan mini project mata kuliah fileciteturn5file0.  
Topik dan konteks analisis dijelaskan dalam proposal & laporan kelompok fileciteturn5file1.

---

## 🗂️ Dataset

📦 **Global Cybersecurity Threats 2015–2024**  
Sumber: Kaggle  
Format: `.csv`

Dataset berisi informasi antara lain:

- Tahun kejadian
- Negara target
- Target industri
- Jenis serangan
- Sumber serangan
- Dampak & estimasi kerugian

File dataset digunakan melalui:

```
Global_Cybersecurity_Threats_2015-2024.csv
```

---

## 🧮 Tahapan Data Mining

Proyek mengikuti alur proses:

### 1️⃣ Data Understanding
- Statistik deskriptif
- Eksplorasi variabel kategorikal & numerik
- Visualisasi distribusi & tren

### 2️⃣ Data Preparation
- Data cleaning & handling missing values
- Label encoding
- Feature selection
- Normalisasi fitur numerik
- Transformasi fitur untuk clustering

### 3️⃣ Clustering Modeling
Algoritma yang diuji / digunakan:

- 📌 K-Means
- 📌 Agglomerative Clustering (opsional)
- 📌 Elbow & Silhouette Score (evaluasi jumlah cluster)

### 4️⃣ Evaluation & Interpretation
- Visualisasi cluster
- Analisis karakteristik tiap cluster
- Insight terkait pola serangan

---

## 📊 Contoh Pertanyaan Analisis

- 🌍 Negara mana yang paling rentan terhadap serangan siber?
- 🛰️ Sumber serangan apa yang paling dominan?
- 🎯 Industri mana yang paling sering menjadi target?
- ⚔️ Apakah tipe serangan tertentu lebih dominan di wilayah tertentu?
- 💰 Apakah kerugian finansial berkorelasi dengan jenis serangan?

Tujuan akhir proyek ini adalah menghasilkan **cluster berbasis karakteristik ancaman siber** yang dapat digunakan sebagai:

- bahan analisis risiko
- referensi kebijakan keamanan siber
- dasar mitigasi serangan per sektor & wilayah

---

## 🛠️ Teknologi yang Digunakan

- 🐍 Python (Jupyter Notebook / Google Colab)
- 📚 Pandas — data processing
- 🔢 NumPy — komputasi numerik
- 🧠 Scikit‑Learn — clustering & evaluasi
- 📊 Matplotlib / Seaborn — visualisasi

Notebook utama proyek:

```
FixProjectDataMining_Kelompok5.ipynb
```

---

## 🚀 Cara Menjalankan Project

1️⃣ Buka notebook di:
- Google Colab **(direkomendasikan)**, atau
- Jupyter Notebook

2️⃣ Pastikan file dataset berada pada path yang sesuai

3️⃣ Jalankan sel notebook secara berurutan:

- Data Understanding
- Data Preparation
- Clustering
- Evaluasi & Interpretasi

---

## 📂 Struktur Proyek (Ringkas)

```text
/Cybersecurity-Attack-Clustering
 ├── data/
 │   └── Global_Cybersecurity_Threats_2015-2024.csv
 ├── notebook/
 │   └── FixProjectDataMining_Kelompok5.ipynb
 ├── docs/
 │   ├── Mini Project Data Mining 2025.pdf
 │   └── MiniProject_DataMining_Kelompok5.pdf
 └── README.md
```

> Struktur folder dapat disesuaikan dengan repository GitHub saat upload.

---

## 👥 Anggota Kelompok

- FLOURESITA K. T. UDAMPO  
- ALIF F. P. MALLYSA  
- BRANDO M. ZUSRIADI  

Program Studi  
**Teknik Informatika — Universitas Sam Ratulangi**

---

## 📌 Status Proyek

🟢 Academic Project — Completed  
🏫 Domain: **Data Mining — Unsupervised Learning (Clustering)**

---

## 📜 Lisensi Penggunaan

Repository ini dibuat untuk keperluan akademik & pembelajaran.  
Penggunaan ulang diperbolehkan dengan mencantumkan atribusi yang sesuai.
