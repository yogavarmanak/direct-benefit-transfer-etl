# Direct Benefit Transfer (DBT – Central)

## 📌 Project Overview

Designed and implemented a scalable ETL architecture supporting government subsidy disbursement workflows under the Direct Benefit Transfer (DBT) system.

This system processes high-volume beneficiary records, performs validation checks, ensures financial integrity, and integrates with PFMS-compliant systems for payment processing and reconciliation.

---

## 🏗️ Architecture Flow

Beneficiary Source Data (JSON / CSV / XML)  
        ↓  
Secure Ingestion via SFTP / API  
        ↓  
Data Validation & Deduplication Framework  
        ↓  
Aadhaar Validation (Verhoeff Algorithm)  
        ↓  
Incremental Processing & Change Tracking  
        ↓  
PFMS XML Generation  
        ↓  
Response Handling & Reconciliation  
        ↓  
PostgreSQL Secure Storage (RBAC + RLS)

---

## 🛠️ Tech Stack

- Python  
- PostgreSQL  
- Apache Airflow  
- SFTP  
- Shell Scripting  
- XML Processing  
- Verhoeff Algorithm Implementation  

---

## 🚀 Key Features

- High-volume beneficiary processing
- Aadhaar number validation using Verhoeff checksum
- Cross-scheme duplicate detection
- Incremental data loading strategy
- PFMS-compliant XML generation
- Automated reconciliation workflow
- Row-Level and Column-Level security implementation
- Structured logging and failure handling

---

## 🔐 Security & Governance

- Role-Based Access Control (RBAC)
- Row-Level Security (RLS)
- Secure credential handling
- Financial validation checks
- Audit logging mechanisms

---

## 📊 Impact

- Improved financial data accuracy
- Reduced manual reconciliation effort
- Enhanced performance through query optimization and indexing
- Built resilient workflow orchestration using Airflow

---

## ⚠️ Note

This repository demonstrates architecture, design patterns, and sample logic only. Sensitive production data and government-specific configurations are not included.
