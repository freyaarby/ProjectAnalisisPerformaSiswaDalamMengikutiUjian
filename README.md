# 📊 Analisis Performa Siswa dalam Mengikuti Ujian

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

Repositori ini berisi analisis data komprehensif mengenai faktor-faktor yang memengaruhi performa akademik siswa berdasarkan nilai ujian. Proyek ini mencakup eksplorasi data (EDA) menggunakan Python di Jupyter Notebook hingga pembuatan visualisasi & laporan interaktif menggunakan Power BI.

---

## 📌 Ringkasan Proyek

Proyek ini bertujuan untuk mengidentifikasi indikator kunci yang berdampak pada hasil ujian siswa (*Math*, *Reading*, dan *Writing*). Dataset berisi **1.000 data siswa** dengan beberapa faktor pendukung seperti keikutsertaan *Test Preparation Course*, latar belakang pendidikan orang tua, jenis kelamin, dan tipe makan siang.

### 📈 Metrics Utama:
* **Total Siswa:** 1,000
* **Skor Rata-Rata Overall:** 67.77
* **Skor Tertinggi:** 100.00
* **Skor Terendah:** 9.00

---

## 🔍 Temuan Utama (Key Insights)

1. 🚀 **Test Preparation Course sebagai *Game Changer***
   * Siswa yang menyelesaikan *test prep course* meraih nilai rata-rata **73**, sedangkan yang tidak mengikuti hanya **65** (+8 poin).
2. 📚 **Tantangan Utama di Mata Pelajaran Matematika**
   * Rata-rata nilai **Matematika (66.09)** merupakan yang terendah jika dibandingkan dengan *Reading* (69.17) dan *Writing* (68.05).
3. 🎓 **Pengaruh Latar Belakang Pendidikan Orang Tua**
   * Terdapat korelasi positif linear: Semakin tinggi tingkat pendidikan orang tua (*Master's Degree* = 73.65), semakin tinggi rata-rata skor yang didapatkan siswa (*High School* = 64.75).

---

## 💡 Rekomendasi Strategis

* 📌 **Pemerataan Akses Test Prep:** Mewajibkan atau memfasilitasi program *test preparation* terutama bagi siswa kategori "Rendah" (28.5%) dan "Sedang" (26.1%).
* 🧮 **Klinik Belajar Matematika:** Menyelenggarakan bimbingan/pendampingan intensif khusus mata pelajaran Matematika guna mendongkrak rata-rata nilai terendah.
* 🤝 **Targeted Mentoring:** Memberikan perhatian dan dukungan belajar ekstra bagi siswa dengan latar belakang pendidikan orang tua *High School*.

---

## 📁 Struktur Repositori

```text
AnalisisPerformaSiswaDalamMengikutiUjian_Portofolio/
├── Dataset/
│   └── students_performance_dashboard.xlsx    # Dataset hasil olahan
├── Images/
│   ├── Distribusi Kategori Performa.png       # Grafik eksplorasi data Python
│   ├── Distribusi Nilai Mata Pelajaran.png
│   ├── Distribusi Perolehan Nilai Berdasarkan Gender.png
│   ├── Distribusi Total Skor.png
│   ├── Korelasi Nilai Keseluruhan.png
│   └── Korelasi Perolehan Nilai Antar-Mata Pelajaran.png
├── Notebook/
│   ├── AnalisisPerformaSiswaUjian.ipynb       # Jupyter Notebook (EDA & Modeling)
│   └── analisisperformasiswaujian.py         # Script Python
├── Visualization/
│   ├── Dashboard Analisis Performa Siswa dalam Mengikuti Ujian.pdf
│   └── Insight Analisis Performa Siswa dalam Mengikuti Ujian.pdf
└── README.md                                  # Dokumentasi proyek
