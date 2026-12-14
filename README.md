# Analisis Business Intelligence — Olist E-Commerce (Brasil)

**Rancangan Implementasi Business Intelligence: Analisis Kinerja Pengiriman, Kepuasan Pelanggan, dan Penjualan pada Marketplace E-Commerce Olist (Brasil)**

Proyek Ujian Akhir Semester (UAS) Mata Kuliah **Kecerdasan Bisnis (IF-A)**, Program Studi Informatika, Fakultas Teknik Industri, Universitas Pembangunan Nasional "Veteran" Yogyakarta (2026).

**Dosen Pengampu:** Eka Indarto, M.Eng.

## Tim Penyusun

| No | Nama Mahasiswa | NIM | Peran Spesifik Proyek |
|---:|---|---|---|
| 1 | Tazkya Syakieb Dwiningtyas | 123240029 | Project Lead dan Business Analyst |
| 2 | Farabian Nabil Alauzi | 123240058 | Data Governance dan Business Impact Analyst |
| 3 | Pande Made Deva Brahmasta | 123240080 | Data Architect, ETL, dan Modeling Specialist |
| 4 | Muhamad Ifsal Fadhilah | 123240138 | Visual Analytics dan Dashboard Specialist |

## Struktur Repositori

```text
.
├── Laporan_UAS_BI_Olist.docx               # Laporan lengkap UAS Kecerdasan Bisnis
├── README.md
└── source_code/
    ├── Source_Code_UAS_BI_Olist.ipynb      # Notebook utama (end-to-end, Run All)
    ├── dataset/                            # Dataset Olist E-Commerce (Kaggle, CC BY-NC-SA 4.0)
    ├── figures/                            # Seluruh diagram arsitektur, grafik analisis, & mockup dashboard
    └── warehouse/
        └── olist_dw.sqlite                 # Gudang data SQLite (skema bintang) hasil ETL
```

## Ringkasan Proyek

Link dataset:https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce 
Notebook [`source_code/Source_Code_UAS_BI_Olist.ipynb`](source_code/Source_Code_UAS_BI_Olist.ipynb) dijalankan dari atas ke bawah (*Run All*) untuk menghasilkan seluruh tabel, metrik, dan visualisasi pada laporan:

1. **Pemuatan Data & Profiling:** Profiling delapan tabel dataset Olist (jumlah baris, kolom, dan *missing values*).
2. **ETL & Data Cleansing:** Pembersihan dan transformasi data berdasarkan temuan profiling.
3. **Data Warehouse (Skema Bintang):** Pembangunan gudang data berbasis SQLite (`source_code/warehouse/olist_dw.sqlite`) beserta pengujian kueri OLAP.
4. **Formulasi KPI:** Perhitungan Key Performance Indicators untuk penjualan (GMV, AOV), kinerja pengiriman, dan kepuasan pelanggan.
5. **Analitik Deskriptif & Prediktif:** Analisis tren penjualan, keterlambatan pengiriman per negara bagian (*state*), hubungan ulasan dengan ketepatan pengiriman, serta pemodelan prediktif (ROC & *feature importance*).
6. **Mockup Dashboard 3 Lapisan:** Desain dashboard eksekutif, manajerial, dan operasional.
7. **Tata Kelola, Roadmap, & ROI:** Perencanaan implementasi (*Gantt roadmap*) dan analisis dampak bisnis.

## Sumber Dataset

* **Brazilian E-Commerce Public Dataset by Olist** (Kaggle, lisensi [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)).
