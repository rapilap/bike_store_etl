# 🚲 Bike Store ETL — Medallion Architecture

Pipeline ETL untuk dataset Bike Store menggunakan arsitektur Medallion (Bronze → Silver → Gold) dengan Google BigQuery sebagai data warehouse.

> **📌 Notebook ini dirancang untuk dijalankan di Google Colab.**
> Klik badge di bawah untuk membuka langsung di Colab.

---

## 📂 Struktur File

| File | Layer | Badge |
|---|---|---|
| `bronze_layer.ipynb` | 🥉 Raw data dari Google Sheets → BigQuery | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rapilap/bike_store_etl/blob/main/Notebooks/1_Bronze_Layer.ipynb) |
| `silver_layer.ipynb` | 🥈 Cleaning & standarisasi data | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rapilap/bike_store_etl/blob/main/Notebooks/2_Silver_Layer.ipynb) |
| `gold_layer.ipynb` | 🥇 Dimension, Fact & Aggregated tables | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rapilap/bike_store_etl/blob/main/Notebooks/3_Gold_Layer.ipynb) |

> **Ganti `USERNAME` dan `REPO_NAME`** sesuai dengan akun dan nama repository GitHub kamu.

---

## 🗂️ Alur Pipeline

```
Google Sheets
     ↓
🥉 Bronze Layer  →  brz_bike_store.*   (raw data + metadata)
     ↓
🥈 Silver Layer  →  slv_bike_store.*   (cleaned, standardized)
     ↓
🥇 Gold Layer    →  gld_bike_store.*   (star schema + aggregations)
```

---

## 🗃️ Tabel Gold Layer

| Tabel | Tipe | Deskripsi |
|---|---|---|
| `dim_customers` | Dimension | Data pelanggan |
| `dim_products` | Dimension | Data produk |
| `dim_stores` | Dimension | Data toko |
| `dim_staffs` | Dimension | Data staf |
| `fact_detail_transaction` | Fact | Transaksi per item order |
| `fact_summary_transaction` | Fact | Ringkasan transaksi per hari |
| `fact_inventory_status` | Fact | Status stok per toko & produk |
| `agg_sales_by_product` | Aggregated | Performa penjualan per produk |
| `agg_sales_by_brand` | Aggregated | Kontribusi revenue per brand |
| `agg_staff_performance` | Aggregated | Performa staf penjualan |

---

## ⚙️ Cara Menjalankan di Google Colab

1. Klik salah satu badge **Open in Colab** di atas
2. Klik **Runtime → Run all** atau jalankan cell satu per satu
3. Saat diminta autentikasi Google, login dengan akun yang punya akses ke GCP project
4. Pastikan `project_id` di cell konfigurasi sudah sesuai dengan GCP project kamu

**Urutan eksekusi:** `bronze_layer` → `silver_layer` → `gold_layer`
