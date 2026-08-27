# 🏦 Finance System Analytics with Apache Spark SQL

A comprehensive Spark SQL data engineering and analytics project built to ingest multi-source financial CSV records, convert them into optimized managed Parquet tables, and perform complex relational and window-based business queries.

---

## 📌 Project Architecture & Workflow

```text
Raw CSV Files (Customer, Account, Loan, Transaction)
                        │
                        ▼
   PySpark Ingestion & Schema Optimization
   (Configured Heap, Adaptive Query Execution)
                        │
                        ▼
    Managed Spark Tables (Parquet Format)
         Database: `finance_system`
                        │
                        ▼
 Spark SQL Analytical Layer (CTEs, Window Functions, Broadcast Joins)
 