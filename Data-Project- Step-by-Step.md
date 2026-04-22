# AI Ready Data — Land Bank Philippines
## Loan Default Prediction Pipeline
### IBM Cloud Pak for Data + IBM Cloud watsonx

> **Author:** Jan Christopher Robin Barria
> **Date:** April 2026
> **Organization:** IBM Philippines
> **Stack:** CP4D 5.2.x · DataStage · IKC · Db2 · Watson Studio · watsonx.data · watsonx.ai · Python

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Results Summary](#3-results-summary)
4. [Environment 1 — CP4D Setup](#4-environment-1--cpd-setup)
5. [Step 1 — Data Governance with IKC](#5-step-1--data-governance-with-ikc)
6. [Step 2 — Synthetic Data Generation](#6-step-2--synthetic-data-generation)
7. [Step 3 — Db2 Ingestion](#7-step-3--db2-ingestion)
8. [Step 4 — DataStage ETL from Db2](#8-step-4--datastage-etl-from-db2)
9. [Step 5 — IKC Data Quality and Enrichment](#9-step-5--ikc-data-quality-and-enrichment)
10. [Step 6 — Data Masking Verification](#10-step-6--data-masking-verification)
11. [Step 7 — Data Cleaning in Python](#11-step-7--data-cleaning-in-python)
12. [Step 8 — Feature Engineering](#12-step-8--feature-engineering)
13. [Step 9 — Manual Model Training](#13-step-9--manual-model-training)
14. [Environment 2 — IBM Cloud watsonx](#14-environment-2--ibm-cloud-watsonx)
15. [Step 10 — watsonx.data Setup](#15-step-10--watsonxdata-setup)
16. [Step 11 — watsonx.ai AutoAI](#16-step-11--watsonxai-autoai)
17. [Step 12 — Real-Time Scoring API](#17-step-12--real-time-scoring-api)
18. [Lessons Learned](#18-lessons-learned)
19. [Troubleshooting](#19-troubleshooting)
20. [Repository Structure](#20-repository-structure)

---

## 1. Project Overview

Land Bank of the Philippines (LANDBANK) is a government-owned bank
serving farmers, fisherfolk, and small businesses nationwide. They are
experiencing a spike in loan defaults, and their current risk models rely
on static credit scores that update only once a month. By the time a
problem is detected, it is already too late.

This project builds a complete AI-Ready Data pipeline that:
- Protects sensitive customer data using IBM Knowledge Catalog
- Ingests raw data into IBM Db2 as the operational landing zone
- Cleans and integrates data using IBM DataStage ETL
- Stores clean data in watsonx.data as the enterprise data lake
- Automatically trains the best ML model using watsonx.ai AutoAI
- Delivers real-time loan scoring decisions via REST API

### Business Flow

```
Old system: One credit score -> monthly update -> react to defaults
New system: 18 features + AI -> real-time API -> predict defaults
```

---

## 2. Architecture

```
ENVIRONMENT 1 — IBM TechZone CP4D on OpenShift
============================================================

Philippine Banking Data (Synthetic — 15,250 records)
          |
          v
IBM Knowledge Catalog (IKC)
  Business Terms: NPL, Default Flag, Days Past Due
  Data Classes:   National ID, Credit Score, Quantity
  Protection:     Masking rules enforce XXXXXXXXXX for non-admins
  Catalog:        LandBank Governed Catalog
          |
          v
Watson Studio Notebook
  5,250 customers (Philippine cities, PhilSys IDs, GCash/Maya)
  5,000 loans (personal, credit_card, SME, housing)
  5,000 credit bureau records
          |
          v
IBM Db2 — LANDBANK Schema
  LANDBANK.CUSTOMER_RAW      5,250 rows
  LANDBANK.LOAN_RAW          5,000 rows
  LANDBANK.CREDIT_BUREAU_RAW 5,000 rows
  Host: 172.30.179.78 (Cluster IP) | Port: 50000 | DB: BLUDB
          |
          v
IBM DataStage ETL (3 parallel pipelines from Db2)
  Customer_RAW_DB2     -> Transformer -> /tmp/customer_clean.csv
  Loan_RAW_DB2         -> Transformer -> /tmp/loan_clean.csv
  CreditBureau_RAW_DB2 -> Transformer -> /tmp/credit_bureau_clean.csv
  Run time: 21 seconds | Status: OK with warnings
          |
          v
IKC Catalog + Metadata Enrichment
  Raw:   customer 92.9% | loan 95.8% | bureau 99.9%
  Clean: employment +30% | digital_wallet +12.5% | income +10.3%
  Masking: national_id shows XXXXXXXXXX for non-admin users


ENVIRONMENT 2 — IBM Cloud watsonx (Toronto ca-tor)
============================================================

Clean CSV Files
          |
          v
watsonx.data (Apache Iceberg on Cloud Object Storage)
  iceberg_data.landbank.customer_clean      5,000 rows
  iceberg_data.landbank.loan_clean          5,000 rows
  iceberg_data.landbank.credit_bureau_clean 5,000 rows
  Engine: Presto (Java) Starter
          |
          v
Feature Engineering (6 new predictive features)
  debt_to_income_ratio  |  loan_to_income_ratio
  dpd_risk_tier         |  is_digital_user
  kyc_score             |  credit_utilization
          |
          v
watsonx.ai AutoAI (10 pipelines tested automatically)
  Best: Pipeline 5 — Snap Random Forest (Batched) — AUC 0.801
  Baseline: Manual Gradient Boosting — AUC 0.5597 (+43% improvement)
          |
          v
Real-Time Scoring REST API
  Endpoint: https://ca-tor.ml.cloud.ibm.com/ml/v4/deployments/landbankscoring
  Low risk  (credit 750, DPD 0, employed):    16.56% -> APPROVE
  High risk (credit 300, DPD 180, unemployed): 30.24% -> REJECT
  Decision threshold: 30%
```

---

## 3. Results Summary

### Model Performance

| Model | Algorithm | AUC Score |
|---|---|---|
| Manual Scikit-learn | Gradient Boosting | 0.5597 |
| AutoAI Best Pipeline | Snap Random Forest (Batched) | 0.801 |
| Improvement | | +43% |

### AutoAI All 10 Pipelines

| Rank | Pipeline | Algorithm | AUC |
|---|---|---|---|
| 1 | Pipeline 5 | Snap Random Forest (Batched) | 0.801 |
| 2 | Pipeline 4 | Snap Random Forest | 0.801 |
| 3 | Pipeline 10 | XGB Classifier (Batched) | 0.800 |
| 4 | Pipeline 9 | XGB Classifier | 0.800 |
| 5 | Pipeline 8 | XGB Classifier | 0.800 |
| 6 | Pipeline 7 | XGB Classifier | 0.800 |
| 7 | Pipeline 3 | Snap Random Forest | 0.800 |
| 8 | Pipeline 2 | Snap Random Forest | 0.800 |
| 9 | Pipeline 1 | Snap Random Forest | 0.796 |
| 10 | Pipeline 6 | XGB Classifier | 0.786 |

### Real-Time Scoring Results

| Customer | Credit Score | DPD | Employment | Probability | Decision |
|---|---|---|---|---|---|
| Low Risk | 750 | 0 days | employed | 16.56% | APPROVE |
| High Risk | 300 | 180 days | unemployed | 30.24% | REJECT |

### DataStage Run Results

```
Customer_RAW_DB2     -> 5,250 records exported  Status: OK
Loan_RAW_DB2         -> 5,000 records exported  Status: OK
CreditBureau_RAW_DB2 -> 5,000 records exported  Status: OK
Run time: 21 seconds
Final: Finished with warnings (warnings are expected and normal)
```

### Data Quality Improvement

| Column | Raw | Clean | Change |
|---|---|---|---|
| employment_status | 54.9% | 84.9% | +30% |
| digital_wallet_user | 69.8% | 82.3% | +12.5% |
| monthly_income | 79.2% | 89.5% | +10.3% |
| national_id | 96.4% | 100% | +3.6% |
| city | 99.6% | 100% | +0.4% |

### watsonx.data Philippine Data

| City | Customers |
|---|---|
| Quezon City | 763 |
| Manila | 759 |
| Davao | 660 |
| Cebu | 622 |
| Makati | 484 |
| Default rate | 20% (998 of 5,000) |

---

## 4. Environment 1 — CP4D Setup

### Reserve TechZone

1. Go to https://techzone.ibm.com
2. Search: `CP4D 5.2.x - Data Governance Configuration with datalineage - OCPv`
3. Select tile with Certified and Pre-warmed badges
4. Fill in:
   - Purpose: Pilot
   - **Region: US East — NEVER Japan or Asia Pacific**
   - End date: 2 weeks from today
5. Submit — wait 15-30 minutes for confirmation email

### Login to OpenShift

```
URL:      from TechZone email (Desktop URL)
Auth:     OpenShift authentication
Username: kubeadmin
Password: from TechZone reservation details
```

### Find CP4D URL

```
OpenShift > Networking > Routes > change Project to: cpd
Click URL in Location column next to route named: cpd
```

### Login to CP4D

```
Auth: OpenShift authentication
Username: kubeadmin
Password: same as OpenShift
```

### Verify Services Running

Menu > Services > Instances — all should show green:

| Service | Type |
|---|---|
| datastage-instance | datastage |
| Analytics-Engine | spark |
| data-management-console | dmc |
| ds-px-default | datastage |
| ca-metastore | db2oltp |

---

## 5. Step 1 — Data Governance with IKC

**Important: Always set up governance FIRST before any data work.**

### Create Categories

```
Menu > Governance > Categories > New category
1. Credit Risk      — credit risk related artifacts
2. Loan Performance — loan performance metrics
```

### Create Business Terms (publish all)

```
Menu > Governance > Business terms > Add business term

Non-Performing Loan (NPL)
  Category: Credit Risk
  Description: Loan with no scheduled payments for 90 or more days

Default Flag
  Category: Credit Risk
  Description: Binary indicator — 1 means defaulted, 0 means not defaulted

Days Past Due (DPD)
  Category: Loan Performance
  Description: Number of days since a scheduled loan payment was missed
```

### Create Data Classes (publish all)

```
Menu > Governance > Data classes > Add data class

Customer ID  | Credit Risk | Unique customer identifier
Credit Score | Credit Risk | Numeric credit risk score from 300 to 850
National ID  | Credit Risk | 16-digit Philippine PhilSys identification number
```

### Create Policy

```
Menu > Governance > Policies > Add policy
Name: Sensitive Data Protection | Category: Credit Risk | Publish
```

### Create Governance Rules (publish both)

```
Menu > Governance > Rules > Add rule > Governance rule

Mask National ID   | Credit Risk | Publish
Mask Monthly Income | Credit Risk | Publish

NOTE: These rules only DOCUMENT the intent. See next section for enforcement.
```

### Create Data Protection Rules (publish both — these actually enforce masking)

```
Menu > Governance > Rules > Add rule > New data protection rule

Rule 1: Mask National ID Data Protection
  IF:   Data class contains any: National ID
  THEN: Redact Columns
        When Column has Data class containing: National ID
        Redaction scope: Complete | Character: X
  Save as draft > Publish

Rule 2: Mask Monthly Income Data Protection
  IF:   Data class contains any: Quantity
  THEN: Redact Columns
        When Column has Data class containing: Quantity
        Redaction scope: Complete | Character: X
  Save as draft > Publish
```

### Create Governed Catalog

```
Menu > Catalogs > All catalogs > Create catalog

Name: LandBank Governed Catalog
Allow reporting on asset metadata: ON
Duplicate handling: Overwrite original assets
Enforce data policies: ON  <- CRITICAL: this activates masking rules
Click Create
```

---

## 6. Step 2 — Synthetic Data Generation

### Create Project and Notebook

```
Menu > Projects > New project > AI-Ready-Data-LandBank

New asset + > Jupyter notebook
Name:    01_synthetic_data_generator
Runtime: Runtime 25.1 on Python 3.12 (1 vCPU, 2 GB RAM)
```

### Cell 1 — Import Libraries

```python
import pandas as pd
import numpy as np
import random
from datetime import datetime, timedelta
import warnings
warnings.filterwarnings('ignore')

random.seed(42)
np.random.seed(42)
N = 5000

def random_date(start, end):
    return start + timedelta(days=random.randint(0, (end - start).days))

customer_ids = [f"CUST{str(i).zfill(6)}" for i in range(1, N+1)]
print("Libraries imported!")
```

### Cell 2 — Generate Customer Data (Philippine-Specific)

```python
ph_cities = [
    "Manila", "Quezon City", "Cebu", "Davao", "Makati",
    "Pasig", "Taguig", "Mandaluyong", "Zamboanga", "Cagayan de Oro"
]

customers = pd.DataFrame({
    "customer_id": customer_ids,
    "full_name": [
        random.choice([f"Name_{i}", None, "", f"NAME_{i}"]) for i in range(N)
    ],
    "date_of_birth": [
        random_date(datetime(1960,1,1), datetime(2000,12,31)).strftime("%Y-%m-%d")
        if random.random() > 0.05 else None for _ in range(N)
    ],
    "national_id": [
        f"{random.randint(1000000000000000, 9999999999999999)}"
        if random.random() > 0.1 else "UNKNOWN" for _ in range(N)
    ],
    "monthly_income": [
        round(random.uniform(15000, 500000), 2)
        if random.random() > 0.15 else None for _ in range(N)
    ],
    "employment_status": np.random.choice(
        ["employed", "self-employed", "unemployed", "EMPLOYED", None],
        N, p=[0.5, 0.2, 0.1, 0.15, 0.05]
    ),
    "city": np.random.choice(
        ph_cities + [None], N,
        p=[0.15, 0.15, 0.12, 0.12, 0.10, 0.08, 0.08, 0.07, 0.07, 0.05, 0.01]
    ),
    "digital_wallet_user": np.random.choice(
        [True, False, None], N, p=[0.65, 0.30, 0.05]
    ),
    "kyc_verified": np.random.choice([True, False], N, p=[0.85, 0.15]),
})

duplicates = customers.sample(frac=0.05)
customers = pd.concat([customers, duplicates]).reset_index(drop=True)
customers.to_csv("customer_data_raw.csv", index=False)
print(f"Customer records: {len(customers)}")
```

### Cell 3 — Generate Loan Data

```python
loan_ids = [f"LOAN{str(i).zfill(7)}" for i in range(1, N+1)]

loans = pd.DataFrame({
    "loan_id": loan_ids,
    "customer_id": np.random.choice(customer_ids, N),
    "loan_type": np.random.choice(
        ["personal", "credit_card", "SME", "housing"], N, p=[0.4, 0.3, 0.2, 0.1]
    ),
    "loan_amount": [
        round(random.uniform(10000, 5000000), 2)
        if random.random() > 0.03 else -999 for _ in range(N)
    ],
    "interest_rate": np.round(np.random.uniform(6.5, 24.0, N), 2),
    "tenure_months": np.random.choice([12, 24, 36, 48, 60], N),
    "origination_date": [
        random_date(datetime(2020,1,1), datetime(2024,12,31)).strftime("%Y-%m-%d")
        for _ in range(N)
    ],
    "days_past_due": np.random.choice(
        [0, 30, 60, 90, 120, 180], N, p=[0.65, 0.10, 0.08, 0.07, 0.05, 0.05]
    ),
    "default_flag": np.random.choice([0, 1], N, p=[0.80, 0.20]),
    "last_payment_amount": [
        round(random.uniform(1000, 50000), 2)
        if random.random() > 0.12 else None for _ in range(N)
    ],
    "payment_channel": np.random.choice(
        ["bank_transfer", "GCash", "Maya", "auto_debit", None],
        N, p=[0.4, 0.2, 0.2, 0.15, 0.05]
    ),
})

loans.to_csv("loan_data_raw.csv", index=False)
print(f"Loan records: {len(loans)}")
```

### Cell 4 — Generate Credit Bureau Data

```python
credit_bureau = pd.DataFrame({
    "customer_id": customer_ids,
    "credit_score": [
        random.randint(300, 850) if random.random() > 0.1 else None
        for _ in range(N)
    ],
    "num_existing_loans": np.random.randint(0, 8, N),
    "num_credit_cards": np.random.randint(0, 5, N),
    "total_outstanding_debt": np.round(np.random.uniform(0, 2000000, N), 2),
    "num_late_payments_12m": np.random.randint(0, 10, N),
    "bureau_report_date": [
        random_date(datetime(2024,1,1), datetime(2024,12,31)).strftime("%Y-%m-%d")
        for _ in range(N)
    ],
})

credit_bureau.to_csv("credit_bureau_raw.csv", index=False)
print(f"Credit bureau records: {len(credit_bureau)}")
print("All 3 datasets generated!")
```

### Cell 5 — Download Files

```python
from IPython.display import HTML
import base64

def make_download_link(filename):
    with open(filename, 'rb') as f:
        data = base64.b64encode(f.read()).decode()
    return f'<a download="{filename}" href="data:text/csv;base64,{data}">Download {filename}</a>'

display(HTML(make_download_link('customer_data_raw.csv')))
display(HTML(make_download_link('loan_data_raw.csv')))
display(HTML(make_download_link('credit_bureau_raw.csv')))
```

---

## 7. Step 3 — Db2 Ingestion

### Find Db2 Connection Details

**Get Cluster IP:**
```
OpenShift > Networking > Services > project: cpd
Search: db2
Click: c-db2oltp-XXXXXXXXXXXXXXX-db2u
Copy: Cluster IP (format: 172.30.XXX.XXX)
```

**Get Password:**
```
OpenShift > Workloads > Secrets > project: cpd
Search: c-db2oltp
Click: c-db2oltp-XXXXXXXXXXXXXXX-instancepassword
Click: Reveal values
Copy: password value
```

### Connect to Db2

```python
import ibm_db

conn_str = (
    "DATABASE=BLUDB;"
    "HOSTNAME=172.30.179.78;"   # Use Cluster IP from OpenShift
    "PORT=50000;"                # Try 50000 first, use 50001 with SECURITY=SSL if needed
    "PROTOCOL=TCPIP;"
    "UID=db2inst1;"
    "PWD=your-password-here;"
)

conn = ibm_db.connect(conn_str, "", "")
print("Connected to Db2!")
```

**Port notes:**
- Port 50000 without SSL works in most cases
- Port 50001 with `SECURITY=SSL;` if 50000 times out
- SSL error code 414 means SSL handshake failed — try without SSL

### Create Schema

```python
try:
    ibm_db.exec_immediate(conn, "CREATE SCHEMA LANDBANK")
    print("Schema LANDBANK created!")
except Exception as e:
    print(f"Schema may already exist: {e}")
```

### Create Tables (always use double quotes around column names)

```python
# Customer table
ibm_db.exec_immediate(conn, """
CREATE TABLE LANDBANK.CUSTOMER_RAW (
    "customer_id"         VARCHAR(20),
    "full_name"           VARCHAR(100),
    "date_of_birth"       VARCHAR(10),
    "national_id"         VARCHAR(20),
    "monthly_income"      DECIMAL(12,2),
    "employment_status"   VARCHAR(20),
    "city"                VARCHAR(50),
    "digital_wallet_user" VARCHAR(5),
    "kyc_verified"        VARCHAR(5)
)
""")
print("CUSTOMER_RAW created!")

# Loan table
ibm_db.exec_immediate(conn, """
CREATE TABLE LANDBANK.LOAN_RAW (
    "loan_id"              VARCHAR(20),
    "customer_id"          VARCHAR(20),
    "loan_type"            VARCHAR(20),
    "loan_amount"          DECIMAL(15,2),
    "interest_rate"        DECIMAL(5,2),
    "tenure_months"        INTEGER,
    "origination_date"     VARCHAR(10),
    "days_past_due"        INTEGER,
    "default_flag"         INTEGER,
    "last_payment_amount"  DECIMAL(12,2),
    "payment_channel"      VARCHAR(20)
)
""")
print("LOAN_RAW created!")

# Credit bureau table
ibm_db.exec_immediate(conn, """
CREATE TABLE LANDBANK.CREDIT_BUREAU_RAW (
    "customer_id"            VARCHAR(20),
    "credit_score"           INTEGER,
    "num_existing_loans"     INTEGER,
    "num_credit_cards"       INTEGER,
    "total_outstanding_debt" DECIMAL(15,2),
    "num_late_payments_12m"  INTEGER,
    "bureau_report_date"     VARCHAR(10)
)
""")
print("CREDIT_BUREAU_RAW created!")
```

**Why double quotes:** Without them, Db2 stores column names as UPPERCASE
(CUSTOMER_ID). DataStage queries with lowercase causing SQLCODE=-206 error.

### Data Loading Function

```python
def load_df_to_db2(conn, df, table_name):
    import numpy as np
    cols = ', '.join([f'"{c}"' for c in df.columns])
    placeholders = ', '.join(['?' for _ in df.columns])
    sql = f'INSERT INTO {table_name} ({cols}) VALUES ({placeholders})'
    stmt = ibm_db.prepare(conn, sql)
    count = 0
    errors = 0
    for _, row in df.iterrows():
        try:
            values = tuple(
                None if (isinstance(v, float) and np.isnan(v))
                else str(v) if not isinstance(v, (int, float, type(None)))
                else v
                for v in row
            )
            ibm_db.execute(stmt, values)
            count += 1
        except Exception as e:
            errors += 1
    print(f"{table_name}: {count:,} rows loaded, {errors} errors")
    return count
```

### Load Tables One at a Time

```python
# Load customer data and verify
load_df_to_db2(conn, customers, "LANDBANK.CUSTOMER_RAW")
result = ibm_db.exec_immediate(conn, "SELECT COUNT(*) FROM LANDBANK.CUSTOMER_RAW")
print(f"CUSTOMER_RAW: {ibm_db.fetch_tuple(result)[0]:,} rows")
# Expected: 5,250 rows

# Load loan data and verify
load_df_to_db2(conn, loans, "LANDBANK.LOAN_RAW")
result = ibm_db.exec_immediate(conn, "SELECT COUNT(*) FROM LANDBANK.LOAN_RAW")
print(f"LOAN_RAW: {ibm_db.fetch_tuple(result)[0]:,} rows")
# Expected: 5,000 rows

# Load credit bureau data and verify
load_df_to_db2(conn, credit_bureau, "LANDBANK.CREDIT_BUREAU_RAW")
result = ibm_db.exec_immediate(conn, "SELECT COUNT(*) FROM LANDBANK.CREDIT_BUREAU_RAW")
print(f"CREDIT_BUREAU_RAW: {ibm_db.fetch_tuple(result)[0]:,} rows")
# Expected: 5,000 rows
```

### Verify Data

```python
print("=== Final Verification ===")
tables = ["LANDBANK.CUSTOMER_RAW", "LANDBANK.LOAN_RAW", "LANDBANK.CREDIT_BUREAU_RAW"]
for table in tables:
    result = ibm_db.exec_immediate(conn, f"SELECT COUNT(*) FROM {table}")
    print(f"{table}: {ibm_db.fetch_tuple(result)[0]:,} rows")

print("\n=== Sample Records ===")
result = ibm_db.exec_immediate(conn,
    'SELECT "customer_id", "full_name", "employment_status", "monthly_income" '
    'FROM LANDBANK.CUSTOMER_RAW FETCH FIRST 5 ROWS ONLY'
)
row = ibm_db.fetch_assoc(result)
while row:
    print(row)
    row = ibm_db.fetch_assoc(result)
```

**If tables show double rows (10,500 instead of 5,250):**
```python
# Truncate and reload
for table in tables:
    ibm_db.exec_immediate(conn, f"TRUNCATE TABLE {table} IMMEDIATE")
    print(f"Truncated: {table}")
# Then reload one at a time as shown above
```

**If tables already exist from a previous session (SQLCODE=-601):**
```python
# Just verify data is still there — no need to recreate
for table in tables:
    result = ibm_db.exec_immediate(conn, f"SELECT COUNT(*) FROM {table}")
    print(f"{table}: {ibm_db.fetch_tuple(result)[0]:,} rows")
# Db2 data survives notebook kernel restarts!
```

---

## 8. Step 4 — DataStage ETL from Db2

### Create DataStage Flow

```
New asset + > DataStage > Transform and integrate data
Name: ETL_LandBank_Cleanse
Check: Create in new browser tab
Click: Create
```

### Add 3 IBM Db2 Source Connectors

For each table drag IBM Db2 from left panel onto canvas and configure:

```
Connector 1: Customer_RAW_DB2
  Host:       172.30.179.78
  Port:       50000 (or 50001 with SSL)
  Database:   BLUDB
  Username:   db2inst1
  Password:   (from instancepassword secret)
  Table name: LANDBANK.CUSTOMER_RAW
  Click Test connection (must show green)
  Click Output tab > Load columns
  Click Save

Connector 2: Loan_RAW_DB2
  (same connection details)
  Table name: LANDBANK.LOAN_RAW

Connector 3: CreditBureau_RAW_DB2
  (same connection details)
  Table name: LANDBANK.CREDIT_BUREAU_RAW
```

### Connect Stages

```
Customer_RAW_DB2     -> Transformer_1 -> Sequential_file_1
Loan_RAW_DB2         -> Transformer_2 -> Sequential_file_2
CreditBureau_RAW_DB2 -> Transformer_3 -> Sequential_file_3
```

### Configure Transformer Output Columns

For each Transformer:
1. Double click > Output tab
2. Columns auto-populate from Db2 source
3. Each shows derivation: Link_1.customer_id (or Link_2, Link_3)
4. No red error icons
5. Save and return

### Configure Sequential File Output Paths

For each Sequential file: double click > Input tab > Properties > File:

```
Sequential_file_1: /tmp/customer_clean.csv
Sequential_file_2: /tmp/loan_clean.csv
Sequential_file_3: /tmp/credit_bureau_clean.csv
```

### Run Settings

```
Settings gear > Run tab > Warning limit: No limit > Apply
```

### Compile and Run

```
Click Save > Compile > wait for "Compile successful" > Run
```

### Expected Log Output

```
Sequential_file_1: Export complete; 5250 records exported, 0 rejected
Sequential_file_2: Export complete; 5000 records exported, 0 rejected
Sequential_file_3: Export complete; 5000 records exported, 0 rejected
Step execution finished with status = OK
Run time: 21 seconds
Finished with warnings (warnings are expected and normal)
```

---

## 9. Step 5 — IKC Data Quality and Enrichment

### Upload and Publish Raw Files

```
Projects > AI-Ready-Data-LandBank > Assets > Import assets
Upload: customer_data_raw.csv, loan_data_raw.csv, credit_bureau_raw.csv
Done

For each file: three dots > Publish to catalog > LandBank Governed Catalog > Publish
```

### Run Metadata Enrichment for Each File

Click on each file > Data quality tab > Create metadata enrichment:

| File | Enrichment Name |
|---|---|
| customer_data_raw.csv | LandBank Customer Data Enrichment |
| loan_data_raw.csv | LandBank Loan Data Enrichment |
| credit_bureau_raw.csv | LandBank Credit Bureau Enrichment |

Settings for all 3:
```
Profile data:                     ON
Assign terms and classifications: ON
Set relationships:                ON
Identify data quality checks:     ON
Run data quality analysis:        ON
Monitor data quality with SLA:    OFF
Categories: Credit Risk + Loan Performance
Sampling:   Moderate
Schedule:   Run after job creation
Scope:      All data assets
```

### Assign Data Classes Manually

IKC auto-assigns some — assign the rest manually by clicking View more
under Data class for each column:

```
customer_data_raw.csv:
  national_id    -> National ID
  monthly_income -> Quantity
  customer_id    -> Customer Number (may be auto-detected)

loan_data_raw.csv:
  loan_amount         -> Quantity
  last_payment_amount -> Quantity
  interest_rate       -> Quantity
  customer_id         -> Customer Number
  (days_past_due and default_flag auto-assigned by IKC!)

credit_bureau_raw.csv:
  credit_score           -> Credit Score
  total_outstanding_debt -> Quantity
  customer_id            -> Customer Number
  num_existing_loans     -> Quantity
  num_credit_cards       -> Quantity
  num_late_payments_12m  -> Quantity
```

### Raw Data Quality Scores

```
customer_data_raw.csv:  92.9%  (employment 54.9%, digital_wallet 69.8%)
loan_data_raw.csv:      95.8%  (loan_amount 89.2%, last_payment 88.3%)
credit_bureau_raw.csv:  99.9%  (near perfect from structured source)
```

---

## 10. Step 6 — Data Masking Verification

### Create Test User Group

```
Menu > Administration > IBM Software Hub
Hamburger > Access Control > User groups > New user group
Name:            LandBank Analysts
Membership type: Assigned
Add member:      cpadmin
Roles:           Data Engineer + Data Steward
Create
```

### Add cpadmin to Catalog

```
Menu > Catalogs > LandBank Governed Catalog > Access control tab
Add collaborators > Add user > search cpadmin > Role: Viewer > Add
```

### Get cpadmin Password

```
OpenShift > Workloads > Secrets > project: cpd
Search: platform-auth-idp-credentials
Click > Reveal values > copy admin_password
```

### Test Masking

```
1. Open Chrome Incognito (Ctrl+Shift+N)
2. Go to CP4D URL
3. Login: IBM Cloud Pak for Data (not OpenShift authentication)
4. Username: cpadmin | Password: (from secret above)
5. Menu > Catalogs > LandBank Governed Catalog
6. Click customer_data_raw.csv > Asset tab
7. Find national_id column

Expected:
  Admin (kubeadmin): 9876543210123456   real value
  Non-admin (cpadmin): XXXXXXXXXX       masked!
```

---

## 11. Step 7 — Data Cleaning in Python

```python
# Clean Customer Data
customers_clean = customers.copy()
customers_clean = customers_clean.drop_duplicates(subset=['customer_id'])
customers_clean['employment_status'] = customers_clean['employment_status'].str.lower().str.strip()
customers_clean['full_name'] = customers_clean['full_name'].fillna('UNKNOWN').replace('', 'UNKNOWN')
customers_clean['national_id'] = customers_clean['national_id'].replace('UNKNOWN', None)
customers_clean['city'] = customers_clean['city'].fillna('UNKNOWN')
customers_clean['digital_wallet_user'] = customers_clean['digital_wallet_user'].fillna(False)
customers_clean.to_csv("customer_data_clean.csv", index=False)
print(f"Customers cleaned: {len(customers_clean):,} rows")

# Clean Loan Data
loans_clean = loans.copy()
loans_clean['loan_amount'] = loans_clean['loan_amount'].replace(-999, None)
loans_clean['last_payment_amount'] = loans_clean['last_payment_amount'].fillna(0)
loans_clean['payment_channel'] = loans_clean['payment_channel'].fillna('unknown')
loans_clean.to_csv("loan_data_clean.csv", index=False)
print(f"Loans cleaned: {len(loans_clean):,} rows")

# Clean Credit Bureau Data
bureau_clean = credit_bureau.copy()
bureau_clean['credit_score'] = bureau_clean['credit_score'].fillna(
    bureau_clean['credit_score'].median()
)
bureau_clean.to_csv("credit_bureau_clean.csv", index=False)
print(f"Bureau cleaned: {len(bureau_clean):,} rows")
print("All clean datasets saved!")
```

### Download Clean Files

```python
from IPython.display import HTML
import base64

def make_download_link(filename):
    with open(filename, 'rb') as f:
        data = base64.b64encode(f.read()).decode()
    return f'<a download="{filename}" href="data:text/csv;base64,{data}">Download {filename}</a>'

display(HTML(make_download_link('customer_data_clean.csv')))
display(HTML(make_download_link('loan_data_clean.csv')))
display(HTML(make_download_link('credit_bureau_clean.csv')))
```

Then upload clean files to project and publish to catalog, then re-run
enrichment on clean files to compare quality scores.

---

## 12. Step 8 — Feature Engineering

```python
import pandas as pd
import numpy as np

customers_clean = pd.read_csv("customer_data_clean.csv")
loans_clean = pd.read_csv("loan_data_clean.csv")
bureau_clean = pd.read_csv("credit_bureau_clean.csv")

merged = loans_clean.merge(customers_clean, on='customer_id', how='left')
merged = merged.merge(bureau_clean, on='customer_id', how='left')
features = merged.copy()

# Feature 1: Debt-to-Income Ratio
features['debt_to_income_ratio'] = np.where(
    features['monthly_income'] > 0,
    features['total_outstanding_debt'] / features['monthly_income'], None
)

# Feature 2: Loan-to-Income Ratio
features['loan_to_income_ratio'] = np.where(
    features['monthly_income'] > 0,
    features['loan_amount'] / features['monthly_income'], None
)

# Feature 3: DPD Risk Tier
features['dpd_risk_tier'] = pd.cut(
    features['days_past_due'], bins=[-1, 0, 30, 90, 999],
    labels=['current', 'watch', 'substandard', 'default']
)

# Feature 4: Digital User (GCash or Maya)
features['is_digital_user'] = features['digital_wallet_user'].apply(
    lambda x: 1 if x == True or str(x).lower() == 'true' else 0
)

# Feature 5: KYC Score
features['kyc_score'] = features['kyc_verified'].apply(
    lambda x: 1 if x == True or str(x).lower() == 'true' else 0
)

# Feature 6: Credit Utilization
features['credit_utilization'] = np.where(
    features['num_credit_cards'] > 0,
    features['num_late_payments_12m'] / features['num_credit_cards'], 0
)

# Select final 19 columns for ML (18 inputs + 1 target)
ml_features = features[[
    'loan_id', 'customer_id', 'default_flag',
    'loan_amount', 'interest_rate', 'tenure_months',
    'days_past_due', 'credit_score', 'num_existing_loans',
    'num_late_payments_12m', 'total_outstanding_debt',
    'debt_to_income_ratio', 'loan_to_income_ratio',
    'credit_utilization', 'is_digital_user', 'kyc_score',
    'loan_type', 'employment_status', 'dpd_risk_tier'
]]

ml_features.to_csv("ml_features.csv", index=False)
print(f"ML features saved: {len(ml_features):,} rows, {len(ml_features.columns)} columns")

display(HTML(make_download_link('ml_features.csv')))
```

---

## 13. Step 9 — Manual Model Training

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.metrics import classification_report, roc_auc_score
import joblib

categorical_cols = ['dpd_risk_tier', 'loan_type', 'employment_status']
le = LabelEncoder()
for col in categorical_cols:
    features[col] = features[col].astype(str).fillna('unknown')
    features[col] = le.fit_transform(features[col])

numeric_cols = [
    'loan_amount', 'interest_rate', 'tenure_months', 'days_past_due',
    'credit_score', 'num_existing_loans', 'num_late_payments_12m',
    'total_outstanding_debt', 'debt_to_income_ratio', 'loan_to_income_ratio',
    'credit_utilization', 'is_digital_user', 'kyc_score'
]

for col in numeric_cols:
    features[col] = pd.to_numeric(features[col], errors='coerce')
    features[col] = features[col].fillna(features[col].median())

feature_cols = numeric_cols + categorical_cols
X = features[feature_cols]
y = features['default_flag']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

model = GradientBoostingClassifier(
    n_estimators=200, learning_rate=0.05, max_depth=5, random_state=42
)
model.fit(X_train_scaled, y_train)

auc = roc_auc_score(y_test, model.predict_proba(X_test_scaled)[:, 1])
print(f"AUC-ROC Score: {auc:.4f}")
# Expected: ~0.5597 (low because synthetic data has no real patterns)

joblib.dump(model, "landbank_default_model.pkl")
joblib.dump(scaler, "landbank_scaler.pkl")
print("Model artifacts saved!")
```

---

## 14. Environment 2 — IBM Cloud watsonx

### Access IBM Cloud

```
1. Log out: https://cloud.ibm.com/logout
2. Go to:   https://cloud.ibm.com/resources
3. Login with IBM ID
4. Top right: click account > switch to itz-saas-044
5. Click notification bell > accept invitation to itz-saas-044
```

### Services Available

| Service | Category | Status |
|---|---|---|
| watsonx.data intelligence | AI/ML | Active |
| watsonx.ai Runtime (wml) | AI/ML | Active |
| watsonx.ai Studio (ws) | AI/ML | Active |
| watsonx.data (wxd) | Databases | Active |
| Cloud Object Storage (cos) | Storage | Active |

---

## 15. Step 10 — watsonx.data Setup

### Open Console

```
IBM Cloud > Resources > wxd-XXXXXXXX (Databases section)
Click on it > Open web console
```

### Setup Wizard (first time only)

```
How to proceed:     Discover COS instance (auto-select)
Query monitoring:   Disabled

Configure Catalog:
  Type: Apache Iceberg
  Name: landbank_catalog

Configure Engine:
  Type:   Presto (Java)
  Name:   landbank-presto
  Config: Standard
  Size:   Starter (2 RUs/hour)
  Associated catalogs: iceberg_data (checked)

Click Create
Wait 1-2 hours — do NOT close or refresh the tab
```

### Add Presto Engine Manually (if Engines shows 0 after waiting)

```
Infrastructure Manager > Add component > IBM Presto
Name: landbank-presto | Type: Presto (Java) | Size: Starter
Associated catalogs: iceberg_data (checked)
Create > wait 5-10 minutes for Running status
```

### Create Schema and Ingest Data

```
Data Manager > Create schema
  Catalog: iceberg_data | Schema: landbank | Create

Ingest data (repeat for each file):
  Upload: customer_data_clean.csv
  Table:  customer_clean
  Strategy: Copy-on-Write | Catalog: iceberg_data | Schema: landbank
  Engine: Lite ingestion | Ingest
  Wait for Finished before next ingestion

Repeat for:
  loan_data_clean.csv     -> loan_clean
  credit_bureau_clean.csv -> credit_bureau_clean
```

### Verify with SQL Queries (run one at a time in Query workspace)

```sql
SELECT COUNT(*) AS total FROM iceberg_data.landbank.customer_clean;
-- Expected: 5000

SELECT city, COUNT(*) AS count
FROM iceberg_data.landbank.customer_clean
GROUP BY city ORDER BY count DESC;
-- Expected: Quezon City 763, Manila 759, Davao 660...

SELECT default_flag, COUNT(*) AS count
FROM iceberg_data.landbank.loan_clean
GROUP BY default_flag;
-- Expected: 0 -> 4002, 1 -> 998

SELECT c.customer_id, c.city, l.loan_amount, l.default_flag, b.credit_score
FROM iceberg_data.landbank.customer_clean c
JOIN iceberg_data.landbank.loan_clean l ON c.customer_id = l.customer_id
JOIN iceberg_data.landbank.credit_bureau_clean b ON c.customer_id = b.customer_id
LIMIT 10;
```

---

## 16. Step 11 — watsonx.ai AutoAI

### Create Project and Associate Service

```
IBM Cloud > ws-XXXXXXXX > Launch > IBM watsonx
Projects > New project > LandBank-AI-Ready-Data > cos service > Create

Manage tab > Services and integrations > Associate service +
Select wml-XXXXXXXX (watsonx.ai Runtime) > Associate
(Required before creating AutoAI experiment)
```

### Upload Data and Create Experiment

```
Assets tab > New asset + > upload ml_features.csv

New asset + > AutoAI experiment
Name:    LandBank Default Prediction AutoAI
Runtime: wml-XXXXXXXX (click Reload if empty)
Create

Configure:
  Data source:       ml_features.csv (Select from project)
  Time series:       No
  Prediction column: default_flag
  Prediction type:   Binary classification
  Positive class:    1
  Fairness:          OFF
  Run experiment     (wait 30-45 minutes)
```

### Save and Deploy Best Model

```
Pipeline Leaderboard > Pipeline 5 (Rank 1, AUC 0.801)
Click Save as > Model
Name: LandBank Default Model AutoAI > Save

Menu > Deployments > Create space: LandBank Production Space
Promote model to space > LandBank Production Space > Promote

LandBank Production Space > Deploy model
Type:         Online
Name:         LandBank Default Scoring API
Serving name: landbankscoring
Create > wait for Deployed status
```

---

## 17. Step 12 — Real-Time Scoring API

### Get API Key

```
https://cloud.ibm.com/iam/apikeys
Create an IBM Cloud API key +
Name: LandBank-Scoring-Key > Create
COPY IMMEDIATELY (shown only once)
NEVER share this key publicly
```

### Scoring Notebook

Create notebook: `02_realtime_scoring` in the watsonx.ai project.

```python
import requests
import json

API_KEY = "your-ibm-cloud-api-key"  # Never share this!

token_response = requests.post(
    'https://iam.cloud.ibm.com/identity/token',
    data={"apikey": API_KEY,
          "grant_type": 'urn:ibm:params:oauth:grant-type:apikey'}
)
mltoken = token_response.json()["access_token"]
print("Token obtained!")

SCORING_URL = "https://ca-tor.ml.cloud.ibm.com/ml/v4/deployments/landbankscoring/predictions?version=2021-05-01"
```

### Model Schema — All 18 Fields Required

```
loan_id (other)           customer_id (other)
loan_amount (double)      interest_rate (double)
tenure_months (integer)   days_past_due (integer)
credit_score (double)     num_existing_loans (integer)
num_late_payments_12m (integer)
total_outstanding_debt (double)
debt_to_income_ratio (double)
loan_to_income_ratio (double)
credit_utilization (double)
is_digital_user (integer)
kyc_score (integer)
loan_type (other)
employment_status (other)
dpd_risk_tier (other)
```

Note: loan_id and customer_id must be included. Omitting them causes
HTTP 400 "Number of features must match" error.

### Decision Function

```python
def make_loan_decision(loan_id, customer_id,
    loan_amount, interest_rate, tenure_months, days_past_due,
    credit_score, num_existing_loans, num_late_payments_12m,
    total_outstanding_debt, debt_to_income_ratio, loan_to_income_ratio,
    credit_utilization, is_digital_user, kyc_score,
    loan_type, employment_status, dpd_risk_tier,
    threshold=0.30):

    payload = {"input_data": [{"fields": [
        "loan_id", "customer_id",
        "loan_amount", "interest_rate", "tenure_months", "days_past_due",
        "credit_score", "num_existing_loans", "num_late_payments_12m",
        "total_outstanding_debt", "debt_to_income_ratio", "loan_to_income_ratio",
        "credit_utilization", "is_digital_user", "kyc_score",
        "loan_type", "employment_status", "dpd_risk_tier"
    ], "values": [[
        loan_id, customer_id,
        float(loan_amount), float(interest_rate), int(tenure_months),
        int(days_past_due), float(credit_score), int(num_existing_loans),
        int(num_late_payments_12m), float(total_outstanding_debt),
        float(debt_to_income_ratio) if debt_to_income_ratio else 0.0,
        float(loan_to_income_ratio) if loan_to_income_ratio else 0.0,
        float(credit_utilization), int(is_digital_user), int(kyc_score),
        loan_type, employment_status, dpd_risk_tier
    ]]}]}

    response = requests.post(
        SCORING_URL, json=payload,
        headers={'Authorization': 'Bearer ' + mltoken,
                 'Content-Type': 'application/json'}
    )
    result = response.json()
    default_prob = result['predictions'][0]['values'][0][1][1]
    decision = "REJECT" if default_prob > threshold else "APPROVE"
    return default_prob, decision
```

### Test Results

```python
# Low Risk Customer
prob, decision = make_loan_decision(
    "LOAN0000001", "CUST000001",
    500000.0, 12.5, 36, 0, 750.0, 1, 0, 100000.0,
    0.5, 0.3, 0.0, 1, 1, "personal", "employed", "current"
)
print(f"Low Risk  -> {prob:.2%} -> {decision}")
# Expected: Low Risk -> 16.56% -> APPROVE

# High Risk Customer
prob, decision = make_loan_decision(
    "LOAN0000002", "CUST000002",
    4000000.0, 24.0, 60, 180, 300.0, 7, 9, 1900000.0,
    12.5, 8.0, 9.0, 0, 0, "personal", "unemployed", "default"
)
print(f"High Risk -> {prob:.2%} -> {decision}")
# Expected: High Risk -> 30.24% -> REJECT

print("\nDecision Threshold: 30%")
print("Below 30% -> APPROVE")
print("Above 30% -> REJECT")
```

---

## 18. Lessons Learned

**Always choose US East region on TechZone.**
Japan and Asia Pacific have known CP4D installation failures.

**Use Cluster IP not hostname for Db2.**
Get it from OpenShift > Networking > Services > project cpd.
Find c-db2oltp-XXXXXXX-db2u and copy the Cluster IP.

**Port 50000 without SSL or 50001 with SSL for Db2.**
If you get SSL error 414, try without SSL on port 50000.
If you get timeout, try with SSL on port 50001.

**Always use double quotes around Db2 column names.**
Without quotes, Db2 stores UPPERCASE. DataStage uses lowercase.
Result: SQLCODE=-206. Always: "customer_id" VARCHAR(20).

**Load Db2 tables one at a time.**
Loading all at once can cause double inserts.
Verify the COUNT after each table before loading the next.

**Db2 data survives notebook kernel restarts.**
If you get "Table already exists" (SQLCODE=-601), the tables are still there.
Just skip CREATE TABLE and verify with COUNT(*) to confirm data is present.

**Governance rules do not enforce masking — data protection rules do.**
You need both. Governance rule = documentation. Data protection rule = enforcement.
Most common IKC mistake: creating only the governance rule.

**DataStage warning limit must be No limit.**
Default is 100 warnings. Our synthetic data generates hundreds.
Always set Settings > Run > Warning limit > No limit before running.

**watsonx.data takes 1-2 hours to provision.**
The timer may appear frozen at 4:10. Leave the tab open and wait.
Check Infrastructure Manager after waiting. Add Presto engine manually if needed.

**Associate wml service before creating AutoAI.**
Project > Manage > Services and integrations > Associate wml service.
Without this, the Runtime dropdown is empty and AutoAI cannot start.

**All 18 fields required in scoring payload.**
Include loan_id and customer_id even though they are not predictive.
Omitting them returns HTTP 400 "Number of features must match."

**Always use Philippine data for Land Bank.**
Use Philippine cities, PhilSys 16-digit IDs, GCash and Maya.
Land Bank is a Filipino bank — Indonesian data is wrong.

---

## 19. Troubleshooting

| Problem | Error | Solution |
|---|---|---|
| Cannot find CP4D URL | Routes page empty | Change Project dropdown to cpd in OpenShift Routes |
| CP4D blank page | White screen | Wait 30-60 more minutes — still installing |
| Wrong region | CP4D never installs | Delete reservation, re-reserve in US East |
| Db2 hostname fails | Unknown host | Use Cluster IP from OpenShift Networking > Services |
| Db2 SSL error 414 | SSL handshake failed | Remove SECURITY=SSL and use port 50000 |
| Db2 timeout | Read timed out | Add SECURITY=SSL and use port 50001 |
| Db2 SQLCODE=-206 | Column not valid | Recreate tables WITH double quotes around column names |
| Db2 SQLCODE=-601 | Table already exists | Table is there from before — just verify with COUNT(*) |
| Double rows in Db2 | Count shows 10500 | TRUNCATE TABLE tablename IMMEDIATE then reload one at a time |
| DataStage compile fails | Property file missing | Set file path in Sequential file > Input > Properties |
| DataStage SQLCODE=-206 | Column not valid | Recreate Db2 tables with lowercase quoted column names |
| DataStage stops | 100 warning limit | Settings > Run > Warning limit > No limit |
| Notebook NameError | Variable not defined | Kernel > Restart and Run All |
| IKC masking not working | Real values visible | Create Data Protection Rule not just Governance Rule |
| watsonx.data stuck | Timer frozen at 4:10 | Wait more or add Presto engine manually |
| AutoAI Runtime empty | No instances in dropdown | Manage > Services and integrations > Associate wml |
| Scoring HTTP 400 | Number of features must match | Include all 18 fields especially loan_id and customer_id |
| Scoring HTTP 401 | Unauthorized | IAM token expired — regenerate token |
| cpadmin login fails | Invalid credentials | Get password from platform-auth-idp-credentials secret |

---

## 20. Repository Structure

```
AI-Ready-Data-LandBank/
│
├── README.md                        <- This file — complete guide
├── PRESENTATION_SCRIPT.md           <- Word-for-word demo script with Q&A
├── SCREENSHOTS_GUIDE.md             <- What to capture and where
├── INTERN_LEARNING_GUIDE.md         <- Learning guide for future interns
│
├── notebooks/
│   ├── 01_synthetic_data_generator.ipynb
│   └── 02_realtime_scoring.ipynb
│
├── screenshots/
│   ├── 01_cpd_services.png
│   ├── 02_ikc_business_terms.png
│   ├── 03_ikc_data_classes.png
│   ├── 04_ikc_policies_rules.png
│   ├── 05_masking_working.png
│   ├── 06_governed_catalog.png
│   ├── 07_raw_data_quality.png
│   ├── 08_clean_data_quality.png
│   ├── 09_db2_tables.png
│   ├── 10_datastage_canvas.png
│   ├── 11_datastage_run.png
│   ├── 12_watsonxdata_infra.png
│   ├── 13_watsonxdata_queries.png
│   ├── 14_autoai_leaderboard.png
│   └── 15_scoring_results.png
│
├── data/
│   ├── customer_data_raw.csv
│   ├── loan_data_raw.csv
│   ├── credit_bureau_raw.csv
│   ├── customer_data_clean.csv
│   ├── loan_data_clean.csv
│   ├── credit_bureau_clean.csv
│   └── ml_features.csv
│
└── models/
    ├── landbank_default_model.pkl
    ├── landbank_scaler.pkl
    └── model_metadata.json
```

---

## Quick Reference

```
Db2 Connection:
  Host:     172.30.179.78 (Cluster IP from OpenShift)
  Port:     50000 (no SSL) or 50001 (with SECURITY=SSL)
  Database: BLUDB
  Username: db2inst1
  Schema:   LANDBANK

DataStage Results:
  Customer_RAW_DB2     -> 5,250 records  Status: OK
  Loan_RAW_DB2         -> 5,000 records  Status: OK
  CreditBureau_RAW_DB2 -> 5,000 records  Status: OK
  Run time: 21 seconds

Scoring Endpoint:
  https://ca-tor.ml.cloud.ibm.com/ml/v4/deployments/landbankscoring/predictions?version=2021-05-01

Model Performance:
  Manual Scikit-learn: 0.5597 AUC
  AutoAI Pipeline 5:   0.801 AUC (+43%)

Final Scoring:
  Low risk  (credit 750, DPD 0):   16.56% -> APPROVE
  High risk (credit 300, DPD 180): 30.24% -> REJECT
  Threshold: 30%
```

---

*AI Ready Data Demo — Land Bank Philippines Credit Risk Prediction*
*Stack: CP4D 5.2.x · DataStage · IKC · Db2 · watsonx.data · watsonx.ai · Python*
*IBM Philippines — April 2026*
