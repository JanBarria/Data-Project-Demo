# Screenshots Guide
## AI Ready Data — Land Bank Philippines
### What to Capture, Where to Find It, and Why It Matters

> Take all screenshots AFTER the full demo is working end-to-end.
> Save all screenshots in the screenshots/ folder in the repository.
> Use the exact filenames listed below for consistency.

---

## Environment 1 — CP4D Screenshots

---

### Screenshot 01 — CP4D Service Instances

![image](https://github.ibm.com/user-attachments/assets/00dabfcf-9557-439d-8157-c21299a8737f)


**Where to Navigate:**
```
CP4D > Hamburger Menu > Services > Instances
```

**What to Capture:**
- All service instances listed with green checkmarks
- Visible services: datastage-instance, Analytics-Engine, data-management-console, ds-px-default

**Why It Matters:**
Proves the CP4D environment is fully configured and all required IBM tools
are running and ready for the demo.

**Tip:** Make the browser window wide so all columns are visible including
the service name and status column.

---

### Screenshot 02 — IKC Business Terms

![image](https://github.ibm.com/user-attachments/assets/4da8dddd-507b-40f0-a0fa-1f7bb21cebf2)


**Where to Navigate:**
```
CP4D > Hamburger Menu > Governance > Business terms > Published tab
```

**What to Capture:**
- All 3 business terms showing Published status:
  - Non-Performing Loan (NPL)
  - Default Flag
  - Days Past Due (DPD)

**Why It Matters:**
Shows the official banking vocabulary defined in IKC — a key requirement
of the IBM L3 Data Governance framework.

---

### Screenshot 03 — IKC Data Classes

![image](https://github.ibm.com/user-attachments/assets/53996d45-c065-4861-b9f0-2436da1cd906)


**Where to Navigate:**
```
CP4D > Hamburger Menu > Governance > Data classes > Published tab
```

**What to Capture:**
- All 3 data classes showing Published status:
  - Customer ID
  - Credit Score
  - National ID

**Why It Matters:**
Data classes are what trigger masking rules automatically.
Without correct data class assignment, masking does not activate.

---

### Screenshot 04 — IKC Policies and Governance Rules

![image](https://github.ibm.com/user-attachments/assets/add2e2d9-2c42-4ba0-a9e9-60656e6eeb7c)


**Where to Navigate:**
```
CP4D > Hamburger Menu > Governance > Rules > Published tab
```

**What to Capture:**
- Sensitive Data Protection policy (Published)
- Mask National ID (governance rule, Published)
- Mask Monthly Income (governance rule, Published)
- Mask National ID Data Protection (data protection rule, Published)
- Mask Monthly Income Data Protection (data protection rule, Published)

**Why It Matters:**
Shows both the documentation layer (governance rules) and the enforcement
layer (data protection rules) are both configured and active.

**Tip:** Take two screenshots — one for policies and one for rules if
they are on separate pages.

---

### Screenshot 05 — Data Masking Working

![image](https://github.ibm.com/user-attachments/assets/b8735b81-b31f-450e-b2bd-e1c543582e20)


**Where to Navigate:**
```
Chrome Incognito > CP4D login as cpadmin >
Catalogs > LandBank Governed Catalog >
customer_data_raw.csv > Asset tab
```

**What to Capture:**
- The national_id column showing XXXXXXXXXX instead of real numbers
- The monthly_income column showing XXXXXXXXXX
- The browser showing cpadmin is logged in (not kubeadmin)

**Why It Matters:**
This is the most impressive screenshot in the demo. It proves the data
protection rules are actually working — sensitive data is automatically
hidden from non-admin users without any manual intervention.

**Tip:** Make sure the username cpadmin is visible in the top right corner
of CP4D. This proves the masking is for a non-admin user.

---

### Screenshot 06 — LandBank Governed Catalog

![image](https://github.ibm.com/user-attachments/assets/75711e80-31ae-4890-941a-e746a1cb69d2)


**Where to Navigate:**
```
CP4D > Hamburger Menu > Catalogs > LandBank Governed Catalog > Assets tab
```

**What to Capture:**
- All 6 data assets listed in the catalog:
  - customer_data_raw.csv
  - loan_data_raw.csv
  - credit_bureau_raw.csv
  - customer_data_clean.csv
  - loan_data_clean.csv
  - credit_bureau_clean.csv

**Why It Matters:**
Shows the catalog is the central governance hub containing both raw
and clean versions of all datasets — enabling data discovery and access
control for the entire team.

---

### Screenshot 07 — Raw Data Quality Scores

![image](https://github.ibm.com/user-attachments/assets/10cf774d-5d75-43aa-9cd9-e787e4759dc9)



**Where to Navigate:**
```
CP4D > Projects > AI-Ready-Data-LandBank > Assets >
customer_data_raw.csv > Data quality tab
(or open the enrichment job results)
```

**What to Capture:**
- Column quality scores for customer_data_raw.csv
- Most important columns to show:
  - employment_status: 54.9% (lowest — mixed case)
  - digital_wallet_user: 69.8% (low — nulls)
  - monthly_income: 79.2% (medium — nulls)

**Why It Matters:**
Shows the data quality BEFORE ETL cleaning. The low scores prove why
DataStage ETL was needed. This is the BEFORE part of the before/after story.

---

### Screenshot 08 — Clean Data Quality Scores

![image](https://github.ibm.com/user-attachments/assets/451faa20-f583-4e2c-99e8-05afc7e031a5)


**Where to Navigate:**
```
CP4D > Projects > AI-Ready-Data-LandBank > Assets >
customer_data_clean.csv > Data quality tab
```

**What to Capture:**
- Column quality scores for customer_data_clean.csv
- Most important to show:
  - employment_status: 84.9% (was 54.9% — +30%)
  - digital_wallet_user: 82.3% (was 69.8% — +12.5%)
  - monthly_income: 89.5% (was 79.2% — +10.3%)

**Why It Matters:**
Shows the data quality AFTER ETL cleaning. The improvement proves
DataStage ETL is working correctly. This is the AFTER part of the story.

**Tip:** If possible take screenshots 07 and 08 side by side for maximum
visual impact during the presentation.

---

### Screenshot 09 — Db2 Table Verification

![image](https://github.ibm.com/user-attachments/assets/f26b4928-a254-4f2d-894d-bba1106375ff)


**Where to Navigate:**
```
Watson Studio Notebook > cell output showing:
LANDBANK.CUSTOMER_RAW:      5,250 rows
LANDBANK.LOAN_RAW:          5,000 rows
LANDBANK.CREDIT_BUREAU_RAW: 5,000 rows
```

**What to Capture:**
- The notebook cell output showing all 3 Db2 tables with row counts
- The sample customer records showing Philippine data and null values

**Why It Matters:**
Proves the raw data was successfully ingested into Db2 as the
operational landing zone — completing the first step of the PPT design.

---

### Screenshot 10 — DataStage Pipeline Canvas

![image](https://github.ibm.com/user-attachments/assets/6bd1e58e-ab66-4f24-aeb4-37b9241f83f1)


**Where to Navigate:**
```
CP4D > Projects > AI-Ready-Data-LandBank >
ETL_LandBank_Cleanse (DataStage flow)
```

**What to Capture:**
- The full canvas showing all 3 pipelines:
  - Customer_RAW_DB2 -> Transformer_1 -> Sequential_file_1
  - Loan_RAW_DB2 -> Transformer_2 -> Sequential_file_2
  - CreditBureau_RAW_DB2 -> Transformer_3 -> Sequential_file_3
- Source nodes should show the Db2 icon

**Why It Matters:**
Shows the visual ETL pipeline connecting Db2 to clean output files.
The 3 parallel pipelines demonstrate enterprise-grade parallel processing.

---

### Screenshot 11 — DataStage Run Successful

![image](https://github.ibm.com/user-attachments/assets/2eddf273-2065-4a29-bf08-912f6663668b)


**Where to Navigate:**
```
CP4D > DataStage > ETL_LandBank_Cleanse >
Logs tab (after run completes)
```

**What to Capture:**
- Log entries showing:
  - Export complete: 5,250 records exported (customer)
  - Export complete: 5,000 records exported (loan)
  - Export complete: 5,000 records exported (bureau)
  - Step execution finished with status = OK
  - Run time information

**Why It Matters:**
Proves the DataStage job ran successfully from start to finish reading
from Db2 and writing to clean output files.

---

## Environment 2 — IBM Cloud watsonx Screenshots

---

### Screenshot 12 — watsonx.data Infrastructure

  ![image](https://github.ibm.com/user-attachments/assets/35c3a1f1-ad52-4dca-8448-edf9536a8d1b)


**Where to Navigate:**
```
watsonx.data > Infrastructure Manager
```

**What to Capture:**
- The infrastructure components showing:
  - Engines: landbank-presto (Running/green)
  - Catalogs: iceberg_data
  - Storage: COS bucket

**Why It Matters:**
Proves the watsonx.data data lake is fully set up with the Presto
query engine, Iceberg catalog, and Cloud Object Storage all running.

---

### Screenshot 13 — watsonx.data SQL Queries

![image](https://github.ibm.com/user-attachments/assets/1531531f-ff05-4fe4-bced-3d3a773cefc6)


**Where to Navigate:**
```
watsonx.data > Query Workspace
```

**What to Capture:**
- The Philippine cities query result showing:
  ```
  Quezon City: 763
  Manila:      759
  Davao:       660
  Cebu:        622
  ```
- Or the 3-table join result showing Philippine banking data

**Why It Matters:**
Proves the Iceberg tables contain real Philippine banking data and
are queryable using standard SQL — the data lake is working.

---

### Screenshot 14 — AutoAI Pipeline Leaderboard

![image](https://github.ibm.com/user-attachments/assets/909cc362-e5ce-4fbd-b59d-55fa4606c477)
![image](https://github.ibm.com/user-attachments/assets/edc6ca07-59d1-41d1-a615-1f31981d904d)
![image](https://github.ibm.com/user-attachments/assets/e1d2fe8f-6ccd-4789-bbc5-60c2574a1b09)
![image](https://github.ibm.com/user-attachments/assets/398bfd8c-add0-4e19-96c0-2dc4c783a5f7)


**Where to Navigate:**
```
watsonx.ai Studio > Projects > LandBank-AI-Ready-Data >
LandBank Default Prediction AutoAI > Pipeline Leaderboard
```

**What to Capture:**
- All 10 pipelines ranked by AUC score
- Most important to show:
  - Pipeline 5: Snap Random Forest (Batched) — AUC 0.801 (Rank 1)
  - Pipeline 4: Snap Random Forest — AUC 0.801 (Rank 2)
  - All enhancement columns: HPO-1, FE, HPO-2, BATCH

**Why It Matters:**
This is the most visually impressive screenshot. It shows AutoAI
automatically finding the best algorithm — Snap Random Forest at 0.801
AUC — 43 percent better than the manual baseline of 0.5597.

**Tip:** Make the browser window wide enough to show all columns including
Pipeline, Algorithm, AUC, and Enhancement columns.

---

### Screenshot 15 — Real-Time Scoring Results

![image](https://github.ibm.com/user-attachments/assets/b9b47f44-8894-41de-a19f-950090c8d396)
![image](https://github.ibm.com/user-attachments/assets/93acb666-dfa7-4deb-bb36-51b02e4849c7)


**Where to Navigate:**
```
watsonx.ai Studio > Notebook 02_realtime_scoring >
Cell output showing APPROVE and REJECT decisions
```

**What to Capture:**
- The complete scoring output showing:
  ```
  Low Risk  -> 16.56% -> APPROVE
  High Risk -> 30.24% -> REJECT
  Decision Threshold: 30%
  Below 30% -> APPROVE
  Above 30% -> REJECT
  ```

**Why It Matters:**
This is the business value — the final output. A real-time API returning
instant approve or reject decisions for any loan application. This
directly solves the business problem stated at the beginning.

---

## Optional Additional Screenshots

---

### Screenshot 16 — Feature Engineering Output

![image](https://github.ibm.com/user-attachments/assets/6ede1372-3601-4b46-ac91-8f2abf23edf1)
![image](https://github.ibm.com/user-attachments/assets/3dfdcdb2-b0aa-4af4-832f-c29addf3837a)


**Where to Navigate:**
```
Watson Studio Notebook > feature engineering cell output
```

**What to Capture:**
- The 6 new features listed with descriptions
- Default rate: 20%
- DPD risk tier distribution

---

### Screenshot 17 — watsonx.data Ingestion History

*![image](https://github.ibm.com/user-attachments/assets/631bbc33-946c-48f3-a41b-919ac074f114)


**Where to Navigate:**
```
watsonx.data > Data Manager > Ingestion jobs
```

**What to Capture:**
- All 3 ingestion jobs showing Finished status
- Each job showing the target Iceberg table name

---

### Screenshot 18 — Model Deployment Status

![image](https://github.ibm.com/user-attachments/assets/c985396a-4e04-4d8f-a4ea-28541a2d4ec6)


**Where to Navigate:**
```
watsonx.ai > Deployments > LandBank Production Space
```

**What to Capture:**
- LandBank Default Scoring API showing Deployed status
- Serving name: landbankscoring

---


*Screenshots Guide — AI Ready Data Demo — Land Bank Philippines*
*Author: Jan Christopher Robin Barria — IBM Philippines — April 2026*
