# 🚀 Enterprise Sales & Finance Lakehouse (Azure | Batch + Streaming)

## 📌 Overview

This project demonstrates a real-world enterprise data platform using Azure services.

It supports:

* Batch ingestion (ADF + CSV/API)
* Real-time streaming (Event Hub)
* Medallion Architecture (Bronze, Silver, Gold)
* Delta Lake + Unity Catalog

---

## 🏗️ Architecture

Producer → Event Hub → Databricks → Bronze → Silver → Gold → Power BI

---

## ⚙️ Tech Stack

* Azure Data Factory
* Azure Data Lake (ADLS Gen2)
* Azure Databricks
* Azure Event Hub
* Delta Lake
* Unity Catalog

---

## 🔥 Features Implemented

* Incremental Load (ADF Watermark)
* CDC Handling
* SCD Type 2 (Customer Dimension)
* Real-time Streaming Pipeline
* Deduplication in Streaming
* Delta Lake Optimization

---

## 🚀 How to Run

### 1. Start API

```bash
python api/api_server.py
```

### 2. Start Streaming Producer

```bash
python streaming/producer.py
```

### 3. Run Databricks Notebooks

* Bronze ingestion
* Silver processing

### 4. Query Data

```sql
SELECT * FROM hp_catalog.silver.stream_sales;
```

---

## 📊 Data Layers

### Bronze

Raw streaming + batch data

### Silver

Cleaned + deduplicated data

### Gold

Business aggregates (coming next)

---

## 💡 Key Learnings

* Handling real-time + batch pipelines
* Streaming architecture using Event Hub
* Delta Lake performance tuning
* Unity Catalog governance

---

## ⚠️ Challenges

* Event Hub integration issues
* Streaming checkpoint configuration
* Schema parsing from binary data
* Deduplication in streaming

---

## 👨‍💻 Author

Abhishek Dasari
Azure Data Engineer
