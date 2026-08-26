# 🚀 Game Sentiment Analysis: Player Insights & Retention Strategy

![Python](https://img.shields.io/badge/Python-3.13.3-blue?style=for-the-badge&logo=python)
![Data Analysis](https://img.shields.io/badge/Analyst-Business_Intelligence-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In--Progress-orange?style=for-the-badge)

## 📌 Project Overview
Proyek ini bertujuan untuk mengekstraksi sentimen komunitas pemain dari ulasan digital pada game berskala global (**Genshin Impact** dan **Honor of Kings**). 

Tujuan utama dari analisis ini adalah untuk memberikan sudut pandang **Business Intelligence** dalam memahami kepuasan pengguna, mengidentifikasi titik permasalahan (*friction points*), dan merumuskan rekomendasi strategis untuk meningkatkan retensi pemain.

## 📊 Key Insights: Genshin Impact Case Study
Berdasarkan pengolahan data menggunakan algoritma *Natural Language Processing* (NLP):

* **Sentiment Score:** 57.4% Positive, 25.9% Negative, 16.6% Neutral.
* **Business Findings:**
    * **High Retention:** Mayoritas pemain (57.4%) memiliki loyalitas tinggi dengan rata-rata skor bintang 4.2.
    * **Friction Point:** 25.9% ulasan negatif berfokus pada mekanisme *quest* yang dianggap terlalu sulit (terutama di wilayah Natlan) dan persepsi monetisasi.
    * **Opportunity:** Kelompok Neutral (16.6%) menunjukkan potensi besar untuk dikonversi menjadi loyalitas jika ada perbaikan pada sisi teknis dan kenyamanan bermain (*Quality of Life*).

## 🛠️ Tech Stack
* **Language:** Python
* **Data Library:** Pandas (Data Cleaning & Processing)
* **NLP:** TextBlob (Sentiment Polarity Scoring)
* **Visualization:** Matplotlib & Seaborn
* **Acquisition:** Google-Play-Scraper (untuk pengambilan data Honor of Kings)

## 📂 Project Structure
```text
├── data/               # Dataset mentah dan bersih (CSV)
├── scripts/            # Script Python untuk scraping & analisis
├── visualizations/     # Hasil grafik analisis sentimen (.png)
└── README.md           # Dokumentasi proyek
