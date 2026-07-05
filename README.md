# 📊 MBG TikTok Sentiment Analysis Dashboard

[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.5-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Recharts](https://img.shields.io/badge/Recharts-3.8-22B573?style=for-the-badge)](https://recharts.org/)

**MBG TikTok Sentiment Analysis Dashboard** adalah aplikasi web interaktif yang dikembangkan sebagai **Proyek Akhir Mata Kuliah Visualisasi Data**. Dashboard ini dirancang untuk melakukan pemantauan, analisis, dan visualisasi data sentimen masyarakat di platform TikTok terkait program **Makan Bergizi Gratis (MBG)** secara real-time dan komprehensif.

---

## ✨ Fitur & Visualisasi Utama

### 1. 🎯 KPI Section (Key Performance Indicators)
Menampilkan ringkasan metrik utama secara cepat, termasuk total interaksi, rata-rata sentimen, jumlah konten yang dianalisis, dan tingkat keterlibatan pengguna TikTok terhadap topik MBG.

### 2. 🎛️ Filter Bar Interaktif (Real-Time Filtering)
Kontrol dinamis untuk menyesuaikan seluruh grafik secara serentak:
- **Pencarian Kata Kunci (*Search Keyword*)**: Memfilter visualisasi berdasarkan kata atau topik spesifik.
- **Filter Sentimen**: Memilih kategori sentimen (**All**, **Positive**, **Negative**, atau **Neutral**).
- **Pengaturan Top N**: Menentukan jumlah batas data teratas yang ingin ditampilkan (misal: 10 atau 20 kata kunci teratas).

### 3. 🥧 Sentiment Pie Chart
Visualisasi proporsi dan persentase distribusi sentimen (Positif, Negatif, dan Netral) dari opini publik di TikTok mengenai program Makan Bergizi Gratis.

### 4. 📊 Keyword Bar Chart
Grafik batang horizontal/vertikal yang menyoroti kata kunci (*keywords*) paling dominan dan sering dibicarakan dalam komentar atau deskripsi video TikTok sesuai filter yang aktif.

### 5. ☁️ Keyword Word Cloud (3D & 2D)
Visualisasi awan kata interaktif berdimensi menggunakan teknologi **D3-Cloud** & **WordCloud** untuk memberikan gambaran intuitif mengenai topik atau isu yang paling mencolok di kalangan warganet.

### 6. 📈 Sentiment Trend Chart & Activity Line Chart
- **Sentiment Trend Chart**: Memantau pergerakan tren sentimen publik dari waktu ke waktu (*time series analysis*).
- **Activity Line Chart**: Menganalisis lonjakan aktivitas tayangan (*views*), komentar, suka (*likes*), dan bagikan (*shares*) terhadap konten terkait MBG.

### 7. 💡 Insight Card (Analisis & Kesimpulan Otomatis)
Kartu ringkasan yang menyajikan poin-poin temuan penting (*key takeaways*) dan analisis kualitatif secara otomatis berdasarkan pola data yang sedang divisualisasikan.

---

## 🛠️ Teknologi & Pustaka (Tech Stack)

Proyek ini dibangun menggunakan teknologi web modern untuk performa tinggi dan desain visual yang responsif:

* **Core Framework**: [React 19](https://react.dev/) + [Vite](https://vitejs.dev/) (ESM Fast Bundler)
* **Styling & UI**: [Tailwind CSS v4](https://tailwindcss.com/) + [React Icons](https://react-icons.github.io/react-icons/)
* **Data Visualization & Charting**:
  * [Chart.js](https://www.chartjs.org/) & `react-chartjs-2`
  * [Recharts](https://recharts.org/)
  * `d3-cloud` & `wordcloud` (Word Cloud Rendering)
* **Tooltip & UI Enhancements**: [Tippy.js](https://atomiks.github.io/tippyjs/)

---

## 📁 Struktur Folder Proyek

```text
mbg-tiktok-sentiment-dashboard/
├── src/
│   ├── components/              # Komponen visualisasi & UI
│   │   ├── KPISection.jsx       # Kartu ringkasan indikator (KPI)
│   │   ├── FilterBar.jsx        # Bar filter pencarian, sentimen, & Top N
│   │   ├── SentimentPieChart.jsx # Grafik distribusi sentimen
│   │   ├── KeywordBarChart.jsx  # Grafik batang kata kunci teratas
│   │   ├── KeywordWordCloud3D.jsx # Visualisasi Word Cloud interaktif
│   │   ├── SentimentTrendChart.jsx # Tren sentimen dari waktu ke waktu
│   │   ├── ActivityLineChart.jsx  # Tren aktivitas & interaksi TikTok
│   │   └── InsightCard.jsx      # Kartu kesimpulan & insight analitik
│   ├── layout/
│   │   └── MainLayout.jsx       # Layout utama dan navigasi dashboard
│   ├── pages/
│   │   └── Dashboard.jsx        # Halaman utama penyatu seluruh visualisasi
│   ├── App.jsx
│   └── main.jsx
├── public/                      # Aset statis & dataset
├── package.json
└── vite.config.js
```

---

## 🚀 Cara Instalasi & Menjalankan secara Lokal

### 1. Prasyarat (Prerequisites)
Pastikan Anda telah menginstal [Node.js](https://nodejs.org/) (versi 18+ direkomendasikan) di komputer Anda.

### 2. Langkah Instalasi
Clone repositori ini dan masuk ke direktori proyek:
```bash
git clone https://github.com/petraadrr/mbg-tiktok-sentiment-dashboard.git
cd mbg-tiktok-sentiment-dashboard
```

### 3. Instalasi Dependensi
Jalankan perintah berikut untuk mengunduh seluruh pustaka yang dibutuhkan:
```bash
npm install
```

### 4. Menjalankan Server Pengembangan (Dev Server)
Jalankan perintah berikut untuk memulai aplikasi di localhost:
```bash
npm run dev
```
Buka browser dan akses URL yang muncul di terminal (biasanya `http://localhost:5173`).

---

## 🏗️ Build untuk Produksi (Production Build)

Untuk membuat *bundle* aplikasi statis yang siap di-deploy (ke Vercel, Netlify, atau GitHub Pages):
```bash
npm run build
npm run preview   # Untuk melihat pratinjau hasil build di lokal
```

---

## 👨‍💻 Kontributor & Lisensi
Proyek Akhir Visualisasi Data — **Program Makan Bergizi Gratis (MBG) TikTok Sentiment Analysis**.
© 2026 Tim Pengembang Dashboard Visualisasi Data.
