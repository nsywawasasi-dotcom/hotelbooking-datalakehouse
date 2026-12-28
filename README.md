# End-to-End Hotel Booking Data Lakehouse & BI Analytics

An applied **Business Intelligence** and **Data Engineering** project built on Docker. It demonstrates a complete enterprise analytics workflow—from automated data ingestion and S3-compatible storage to sensitive data masking (PII removal) and interactive executive reporting for hotel operations in Portugal (*Lisbon & Algarve, 2015–2017*).

---

## System Architecture & Workflow

`Raw CSV` ➔ `Apache NiFi (Ingestion)` ➔ `MinIO (S3 Data Lake)` ➔ `Dremio (SQL Cleansing)` ➔ `Power BI (Dashboard)`

1. **Containerized Environment (Docker):** Runs all data pipeline tools inside isolated Docker containers on a shared internal network.
2. **Automated Ingestion (Apache NiFi):** Watches a local folder using `GetFile` and automatically uploads raw booking records to the data lake via `PutS3Object`.
3. **S3-Compatible Data Lake (MinIO):** Stores raw CSV files inside the `hotelbooking-datalake/raw/` bucket as a central data repository.
4. **Data Cleansing & PII Masking (Dremio):** Queries raw files directly from MinIO and creates a clean SQL view (`hotelbooking_clean`) that:
   - Removes sensitive guest information (*PII*: full names, emails, phone numbers, and credit card details).
   - Fixes missing values (`NA`/`NULL`) in `children` and `country`, and formats numeric pricing columns (`adr`).
5. **Executive Reporting (Power BI):** Connects directly to Dremio via ODBC (port `31010`) to visualize booking trends, cancellation drivers, and seasonal demand.

---

## Tech Stack
- **Infrastructure:** Docker, Docker Compose
- **Data Ingestion:** Apache NiFi
- **Data Lake Storage:** MinIO (S3-Compatible Object Storage)
- **Data Lakehouse & SQL:** Dremio
- **Business Intelligence:** Microsoft Power BI

---

## Key Business Insights (Lisbon & Algarve Market Context)

1. **OTA "Window Shopping" (36.72% Canceled on Online TA)**
   - Overall cancellations sit at **37.04%** out of **119.39K** bookings, with **Online TA** alone seeing a **36.72%** cancellation rate. European travelers frequently book multiple hotels early using *Free Cancellation* (*No Deposit*) to lock in good rates, then cancel last-minute once flight prices or travel plans change—creating fake ("phantom") demand.
2. **Non-Refund Bulk Anomaly (99.36% Canceled)**
   - Surprisingly, **Non-Refund** bookings have a **99.36%** cancellation rate. This is driven by European tour operators (**Groups**) who block dozens of rooms in bulk for summer tour packages and cancel them together if not enough tourists sign up.
3. **European Summer Surge (May–Aug)**
   - Bookings spike between **May and August** during European school and summer holidays. Beach resorts in **Algarve** see sharp seasonal swings, while **Lisbon's** City Hotel stays steadier year-round thanks to corporate travel.
4. **Short-Haul PRT vs. Long-Haul EU North**
   - Local guests from **Portugal (PRT)** and neighboring **Spain (ESP)** tend to book last-minute for quick weekend getaways, whereas tourists from Northern Europe (**GBR, FRA, DEU**) book flights and stays months in advance.

## Business Recommendations
- **Smarter Deposit & Early-Bird Rules:** Offer a **10–15% discount** on *Non-Refundable* rates for Online TA guests booking >60 days ahead, and require a **20–30% upfront deposit** for *Groups* booking more than 5 rooms.
- **Controlled Overbooking in Peak Months:** Use historical Online TA cancellation data to apply a **10–15% controlled overbooking** buffer in **July–August** so rooms do not sit empty after last-minute cancellations.
- **Winter "Workation" & Long-Stay Packages (Nov–Jan):** Target remote workers and retirees from the UK, Germany, and Northern Europe with discounted long-stay packages during winter to boost off-peak occupancy in Algarve.

---

## Pipeline Documentation

### 1. Data Cleansing & PII Removal (Dremio)
![Dremio Cleaning](images/dremio_cleaning.png)

### 2. Business Intelligence Dashboard (Power BI)
![Power BI Dashboard](images/powerbi_dashboard.png)
