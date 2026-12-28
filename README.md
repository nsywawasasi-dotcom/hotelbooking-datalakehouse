# End-to-End Hotel Booking Data Lakehouse Pipeline

Proyek **Data Engineering** dan **Business Intelligence** end-to-end berbasis Docker yang mengotomatiskan proses *data ingestion*, penyimpanan *Data Lake*, pembersihan data sensitif (*PII removal*), hingga visualisasi dashboard interaktif.

## Arsitektur Sistem
`Raw CSV` ➔ `Apache NiFi (Ingestion)` ➔ `MinIO (S3 Data Lake)` ➔ `Dremio (Data Lakehouse & SQL Cleansing)` ➔ `Power BI (Dashboard)`

## Tech Stack
- **Containerization:** Docker & Docker Compose
- **Data Ingestion:** Apache NiFi (`GetFile`, `PutS3Object`)
- **Data Lake Storage:** MinIO (S3-Compatible Object Storage)
- **Data Lakehouse & Transformation:** Dremio (SQL Virtual Dataset, Data Cleansing, & PII Removal)
- **Data Visualization:** Microsoft Power BI

## Key Business Insights (2015–2017)
- **High Cancellation Rate:** Tingkat pembatalan pemesanan mencapai **37.04%** dari total **119.39K** pemesanan, dengan segmen **Online TA** dan **Groups** menyumbang volume pembatalan tertinggi.
- **Seasonality:** Puncak pemesanan (*peak season*) terjadi pada bulan **Juli–Agustus**, dengan *City Hotel* mendominasi volume reservasi dibanding *Resort Hotel*.
- **Market Concentration:** Mayoritas tamu berasal dari **Portugal (PRT)**, diikuti oleh Inggris (**GBR**), Prancis (**FRA**), Spanyol (**ESP**), dan Jerman (**DEU**).

## Dokumentasi Pipeline
### 1. Data Cleansing & PII Removal (Dremio)
![Dremio Cleaning](images/dremio_cleaning.png)

### 2. Business Intelligence Dashboard (Power BI)
![Power BI Dashboard](images/powerbi_dashboard.png)
