# Intern Learning Guide
## AI Ready Data — Land Bank Philippines
### Everything You Need to Know to Understand and Reproduce This Project

> Written by: Jan Christopher Robin Barria
> Date: April 2026
> For: Future IBM Philippines Interns

---

## How to Use This Guide

Read this from start to finish like a story. Each chapter builds on the
previous one. By the end you will understand every part of the project
well enough to explain it to anyone and reproduce it yourself from scratch.

---

## Chapter 1 — The Business Problem

### What is Land Bank of the Philippines?

Land Bank of the Philippines (LANDBANK) is a government-owned bank that
serves farmers, fisherfolk, small businesses, and communities across the
Philippines. They offer personal loans, credit cards, SME financing, and
housing loans.

### What Problem Are We Solving?

Land Bank is seeing more customers defaulting on their loans — meaning
they stop making payments. This is called a Non-Performing Loan or NPL.

The problem with their current system:
- It uses only one number — the credit score — to decide loan approvals
- It updates only once a month
- By the time it detects a problem the damage is already done
- They react to defaults instead of predicting them

Think of it like driving a car by only looking in the rear-view mirror.

### What Does Our Solution Do?

We build a system that:

```
Takes data from 3 sources
        |
        v
Cleans and governs the data
        |
        v
Creates 6 new predictive signals
        |
        v
Trains an AI model automatically
        |
        v
Returns instant APPROVE or REJECT decisions
```

Now the bank can look FORWARD instead of backward.

---

## Chapter 2 — What is AI-Ready Data?

### The Cake Analogy

Imagine you want to bake a cake. You have all the ingredients but:
- Some eggs are broken
- The flour bag has no label
- The sugar and salt look identical
- Some ingredients expired

You HAVE everything but the cake will fail because the ingredients are
not READY.

This is exactly the problem with data in most companies. They HAVE data
but it is not AI-ready because it has missing values, inconsistent formats,
duplicates, and nobody knows what the columns actually mean.

AI-Ready Data means making your data clean, understood, governed, and
structured so AI models can actually learn from it reliably.

### The Six Pillars

```
1. Integrated    — Data from all sources combined in one place
2. High Quality  — Clean, complete, consistent, no duplicates
3. Real-Time     — Updated continuously not monthly
4. Governed      — Classified, protected, auditable
5. Engineered    — Transformed into meaningful features for AI
6. Scalable      — Can handle millions of records not just thousands
```

---

## Chapter 3 — The Tools We Used and Why

### IBM Cloud Pak for Data (CP4D)

Think of CP4D as a shopping mall for data tools. Instead of installing
10 different programs on your laptop, IBM puts them all in one browser.

```
CP4D contains:
  Watson Studio        — where we write Python notebooks
  DataStage            — where we build ETL pipelines
  IBM Knowledge Catalog — where we govern and protect data
  Db2                  — where we store structured data
```

### IBM Cloud watsonx

A separate cloud platform with advanced AI tools:

```
watsonx.data  — enterprise data lake (Apache Iceberg format)
watsonx.ai    — automated machine learning (AutoAI)
Watson ML     — model deployment and REST API
```

### Red Hat OpenShift

The container platform that runs CP4D. Think of it as the building
that the CP4D mall sits inside.

### IBM TechZone

IBM's internal demo environment reservation system. IBMers use this to
reserve pre-configured cloud environments without paying for them.

---

## Chapter 4 — Understanding Data Governance and IKC

### What Is Data Governance?

Data governance is the set of rules, processes, and responsibilities
that control how data is collected, stored, used, and protected.

Think of it like traffic laws:
- Without laws: chaos, accidents, no accountability
- With laws: order, safety, clear rules for everyone

### The Five Things We Set Up in IKC

#### 1. Categories — Folders to Organize Everything

We created two folders:
- Credit Risk — for credit risk related artifacts
- Loan Performance — for loan performance metrics

#### 2. Business Terms — The Official Dictionary

Official definitions agreed by everyone in the organization. In banking
different departments use the same words differently. Business terms
create ONE agreed definition.

| Term | Meaning | Why It Matters |
|---|---|---|
| Non-Performing Loan (NPL) | Loan with no payment for 90+ days | Regulators measure this |
| Default Flag | 1=defaulted, 0=not defaulted | Target our AI predicts |
| Days Past Due (DPD) | Days since last payment missed | Key risk signal |

#### 3. Data Classes — Labels for Column Types

Tags that identify what type of information a column contains. When you
tag national_id as National ID data class, IKC knows to automatically
apply masking protection to it.

| Data Class | Column Tagged | Protected? |
|---|---|---|
| Customer ID | customer_id | No |
| Credit Score | credit_score | Yes |
| National ID | national_id | Yes |

#### 4. The Critical Difference — Governance Rules vs Data Protection Rules

This is the most important concept in IKC and the most common mistake.

```
Governance Rule:
  What it is:  A policy DOCUMENT saying what should happen
  What it does: NOTHING technically — just documentation
  Think of it as: A company policy written on paper

Data Protection Rule:
  What it is:  A technical enforcement mechanism
  What it does: ACTUALLY masks the data when users access it
  Think of it as: The security guard enforcing the policy
```

You need BOTH. The governance rule explains WHY. The data protection rule
does the actual enforcement.

If masking is not working — you created only a governance rule.
Create a data protection rule to actually enforce it.

#### 5. Governed Catalog — The Central Library

A searchable library where all data assets live under governance.
The most important setting is Enforce data policies which must be ON.
Without this setting the masking rules will not activate.

### How to Verify Masking Is Working

```
Step 1: Create a non-admin user (Data Engineer role)
Step 2: Add them to the catalog as Viewer
Step 3: Log in as them in Chrome Incognito
Step 4: Open the data asset in the catalog
Step 5: Check national_id column

If masking works:    XXXXXXXXXX (masked)
If masking fails:    9876543210123456 (real value)
```

If masking fails:
- Check that Data Protection Rule is Published (not just Governance Rule)
- Check that Enforce data policies is ON in catalog Settings
- Check that national_id column has National ID data class assigned

---

## Chapter 5 — Synthetic Data and Why We Added Problems on Purpose

### Why Synthetic Data?

Real banking data is protected by the Philippine Data Privacy Act and
BSP regulations. We cannot use actual customer records in a demo
environment. Synthetic data creates fake data that looks real — same
structure, same problems, but no real people are exposed.

### The Intentional Data Quality Problems

We added these problems to simulate real banking data:

```
15% of monthly_income values   -> NULL (missing income verification)
10% of national_id values      -> "UNKNOWN" (failed KYC)
5% of customer records         -> duplicates (system migration errors)
employment_status              -> mixed case ("employed" vs "EMPLOYED")
5% of date_of_birth values     -> NULL (incomplete applications)
```

These problems serve two purposes:
1. They make the demo realistic — real banking data ALWAYS has these issues
2. They give DataStage actual problems to fix so we can show improvement

### Philippine-Specific Data We Used

```
Cities:         Manila, Quezon City, Cebu, Davao, Makati, Pasig,
                Taguig, Mandaluyong, Zamboanga, Cagayan de Oro
National ID:    16-digit PhilSys format
Monthly income: PHP 15,000 to PHP 500,000
Loan amounts:   PHP 10,000 to PHP 5,000,000
Payment:        GCash, Maya, bank_transfer, auto_debit
Loan types:     personal, credit_card, SME, housing
```

Land Bank is a PHILIPPINE bank. Always use Philippine data.

---

## Chapter 6 — Db2 — The Operational Landing Zone

### Why Db2?

In enterprise banking architecture, raw data from the core banking system
goes to an operational database first. Db2 serves as this landing zone.
DataStage then reads from Db2 — not from raw files.

This is the correct enterprise pattern and matches the original project design.

### Critical Lessons About Db2 in CP4D

Lesson 1 — Use Cluster IP not hostname:
The hostname c-db2oltp-XXXXXXX-db2u.cpd.svc.cluster.local does not
resolve from DataStage. Get the Cluster IP from OpenShift > Networking >
Services > project cpd. Look for the service named c-db2oltp-XXXXXXX-db2u
and copy the Cluster IP (format: 172.30.XXX.XXX).

Lesson 2 — Port depends on SSL settings:
- Port 50001 with SECURITY=SSL in connection string
- Port 50000 without SECURITY=SSL
Try port 50001 with SSL first. If you get SSL error 414, try port 50000
without the SECURITY=SSL line.

Lesson 3 — Column names must use double quotes:
Without double quotes in CREATE TABLE, Db2 stores column names as
UPPERCASE (CUSTOMER_ID). DataStage queries with lowercase ("customer_id")
causing SQLCODE=-206. Always write "customer_id" with double quotes.

Lesson 4 — Load tables one at a time:
Loading all tables at once in a loop can cause double inserts. Always
load one table, verify the COUNT, then load the next table.

Lesson 5 — Tables survive notebook restarts:
Even when the notebook kernel resets and variables are lost, the Db2
tables and data remain. You just need to reconnect to Db2. You do not
need to recreate tables or reload data unless they are empty.

---

## Chapter 7 — DataStage ETL

### What Is ETL?

ETL means Extract, Transform, Load.

```
Extract   = read raw data from Db2 source tables
Transform = clean and normalize (fix case, handle nulls)
Load      = write clean data to output files
```

### Why DataStage Instead of Just Python?

```
Python (Pandas)                  DataStage
Good for small data              Built for big data (millions of rows)
One computer, one thread         Multiple servers, parallel processing
No visual lineage                Full visual flow diagram
Manual governance                Native IKC integration
You write code                   You configure visually
```

For a bank processing millions of transactions daily, DataStage is the
right tool.

### The DataStage Flow We Built

```
Customer_RAW_DB2     -> Transformer_1 -> Sequential_file_1 (/tmp/customer_clean.csv)
Loan_RAW_DB2         -> Transformer_2 -> Sequential_file_2 (/tmp/loan_clean.csv)
CreditBureau_RAW_DB2 -> Transformer_3 -> Sequential_file_3 (/tmp/credit_bureau_clean.csv)
```

Three pipelines run in parallel. Each reads from Db2, applies
transformations in the Transformer stage, and writes to a clean output file.

### The Warning Limit Setting

Always go to Settings > Run > Warning limit > No limit before running.
The default is 100 warnings before the job stops. Our synthetic data
with intentional nulls generates hundreds of warnings. This is the most
common DataStage mistake that new interns make.

### The Warnings Are Normal

The run logs will show warnings like:
```
Field "monthly_income" has import error — data is empty
```

This means DataStage found a null value and flagged it. This is EXPECTED.
It proves the data quality problems exist. The job still completes
successfully with status = OK even with hundreds of warnings.

---

## Chapter 8 — Data Quality Before and After

### Raw Data Quality Scores

```
customer_data_raw.csv:
  employment_status   54.9%  <- mixed case (lowest!)
  digital_wallet_user 69.8%  <- null values
  monthly_income      79.2%  <- 15% missing

loan_data_raw.csv:
  days_past_due       82.6%  <- auto-assigned DPD business term!
  loan_amount         89.2%  <- sentinel -999 values

credit_bureau_raw.csv:
  All columns         99.9%  <- near perfect (structured source)
```

IKC also automatically detected and assigned our business terms to the
correct columns. Days Past Due and Default Flag were auto-assigned to
the right columns without any manual work. This is AI-assisted governance.

### Clean Data Quality Scores After ETL

```
employment_status   54.9% -> 84.9%  (+30% from lowercase normalization)
digital_wallet_user 69.8% -> 82.3%  (+12.5% from null filling)
monthly_income      79.2% -> 89.5%  (+10.3% from null handling)
national_id         96.4% -> 100.0% (+3.6% from removing UNKNOWN)
city                99.6% -> 100.0% (+0.4% from null filling)
```

This improvement is the proof that the pipeline is working correctly.

---

## Chapter 9 — Feature Engineering

### What Is Feature Engineering?

Raw data tells you WHAT happened. Features tell you WHAT IT MEANS.

Example:
```
Raw:     days_past_due = 95
Feature: dpd_risk_tier = "substandard"
```

The model understands risk tiers much better than raw numbers.

### The Six Features We Created and Why

Feature 1 — Debt-to-Income Ratio:
```
debt_to_income_ratio = total_outstanding_debt / monthly_income
```
If someone earns PHP 25,000 per month but already owes PHP 500,000,
their ratio is 20. Adding more debt on top is very risky.

Feature 2 — Loan-to-Income Ratio:
```
loan_to_income_ratio = loan_amount / monthly_income
```
A PHP 100,000 loan to someone earning PHP 5,000 per month is very
different from the same loan to someone earning PHP 50,000 per month.

Feature 3 — DPD Risk Tier:
```
dpd_risk_tier = cut(days_past_due, [-1, 0, 30, 90, 999])
  0 days      -> current      (paying on time)
  1-30 days   -> watch        (slightly late)
  31-90 days  -> substandard  (problematic)
  90+ days    -> default      (very high risk — likely NPL)
```

Feature 4 — Digital User:
```
is_digital_user = 1 if uses GCash or Maya else 0
```
Research shows GCash and Maya users in the Philippines have better
payment discipline. This is alternative data — not from the credit bureau.

Feature 5 — KYC Score:
```
kyc_score = 1 if kyc_verified else 0
```
Verified customers are more committed and less likely to commit fraud.

Feature 6 — Credit Utilization:
```
credit_utilization = num_late_payments_12m / num_credit_cards
```
How many of their credit cards had late payments in the last 12 months?
High utilization means poor payment habits across all accounts.

---

## Chapter 10 — Understanding the AI Model

### What Is Machine Learning?

A machine learning model finds patterns in historical data and uses those
patterns to make predictions on new data.

Imagine 5,000 past loan applications where you know who eventually
defaulted. The model analyzes all of them, finds the patterns, then
predicts whether a NEW customer will default.

### Manual Model vs AutoAI

```
Manual (Scikit-learn Gradient Boosting):
  We chose the algorithm
  We set the parameters manually
  AUC score: 0.5597
  Conclusion: barely better than random guessing

AutoAI (watsonx.ai):
  Automatically tested 10 different algorithms
  Applied hyperparameter optimization
  Applied feature engineering
  Best result: AUC 0.801 (Snap Random Forest)
  Improvement: +43% over manual model
```

### Understanding AUC Score

```
AUC = 0.5  -> random guessing (coin flip — terrible)
AUC = 0.6  -> slightly better than random (poor)
AUC = 0.7  -> reasonable (fair)
AUC = 0.8  -> good model (our AutoAI result)
AUC = 0.9  -> excellent model
AUC = 1.0  -> perfect model (means overfitting — too good to be true)
```

### Why Our Manual AUC is 0.56

Synthetic data has NO real patterns. The default_flag was randomly
assigned with no actual correlation to credit score, income, or any
other variable. We gave the model noise and asked it to find a signal.
Do not spend time trying to improve the manual model. It is intentionally
showing the baseline. AutoAI's 0.801 is the meaningful result.

With real banking data that has actual behavioral patterns, expect
0.75 to 0.85 AUC.

---

## Chapter 11 — Real-Time Scoring API

### What Happens When We Score a Loan?

```
Step 1: Loan officer submits application
Step 2: Python sends POST request to scoring API
Step 3: API authenticates with IBM Cloud IAM token
Step 4: Model processes all 18 input fields simultaneously
Step 5: Returns: default_probability = 0.1656 (16.56%)
Step 6: Apply threshold: 16.56% < 30% -> APPROVE
Step 7: Decision shown instantly
```

### The Decision Threshold

```
Default probability < 30%  ->  APPROVE
Default probability > 30%  ->  REJECT
```

This threshold is a BUSINESS decision not a technical one. Different
banks use different thresholds based on their risk appetite. A very
conservative bank might use 20 percent. An aggressive bank might use
40 percent.

### The 18 Fields the Model Needs

The AutoAI model was trained on all 18 columns from ml_features.csv.
You must provide all 18 in every scoring request. If you omit even one
you get HTTP 400 error "Number of features must match."

The 18 fields are:
```
loan_id, customer_id (identifiers — must include even though not predictive)
loan_amount, interest_rate, tenure_months (loan details)
days_past_due, credit_score (risk signals)
num_existing_loans, num_late_payments_12m, total_outstanding_debt (bureau)
debt_to_income_ratio, loan_to_income_ratio (engineered ratios)
credit_utilization, is_digital_user, kyc_score (engineered signals)
loan_type, employment_status, dpd_risk_tier (categorical)
```

### Final Results

```
Low Risk Customer:
  Credit Score: 750 | DPD: 0 days | Employed | KYC verified | Uses GCash
  Default Probability: 16.56%
  Decision: APPROVE

High Risk Customer:
  Credit Score: 300 | DPD: 180 days | Unemployed | No KYC | No digital
  Default Probability: 30.24%
  Decision: REJECT
```

---

## Chapter 12 — Step-by-Step Reproduction Guide

### What You Need Before Starting

```
IBM ID           — register at ibm.com if you do not have one
TechZone access  — ask your manager to invite you
Chrome browser   — recommended for best compatibility
No local install — everything runs in the browser
```

### Complete Reproduction Order

```
DAY 1 MORNING — Reserve Environment and Set Up Governance

1.  Go to techzone.ibm.com
2.  Search: CP4D 5.2.x - Data Governance Configuration with datalineage - OCPv
3.  Select tile with Certified AND Pre-warmed badges
4.  REGION: US East — NEVER choose Japan or Asia Pacific
5.  End date: 2 weeks from today
6.  Submit and wait 15-30 minutes for confirmation email

7.  Open Desktop URL from email
8.  Login: OpenShift authentication > kubeadmin > (password from email)

9.  OpenShift > Networking > Routes > change project to cpd
10. Click the CP4D URL in the Location column

11. CP4D login: OpenShift authentication > kubeadmin

12. Verify services: Menu > Services > Instances > all green

13. SET UP IKC FIRST — do not skip this order:

    Menu > Governance > Categories
    Create: Credit Risk
    Create: Loan Performance

    Menu > Governance > Business terms > Add > publish each:
    Non-Performing Loan (NPL) — Credit Risk
    Default Flag — Credit Risk
    Days Past Due (DPD) — Loan Performance

    Menu > Governance > Data classes > Add > publish each:
    Customer ID — Credit Risk
    Credit Score — Credit Risk
    National ID — Credit Risk

    Menu > Governance > Policies > Add > publish:
    Sensitive Data Protection — Credit Risk

    Menu > Governance > Rules > Add rule > Governance rule > publish each:
    Mask National ID — Credit Risk
    Mask Monthly Income — Credit Risk

    Menu > Governance > Rules > Add rule > New data protection rule:
    Mask National ID Data Protection:
      IF Data class contains any: National ID
      THEN Redact Columns > Data class: National ID > Complete > X
      Publish

    Mask Monthly Income Data Protection:
      IF Data class contains any: Quantity
      THEN Redact Columns > Data class: Quantity > Complete > X
      Publish

    Menu > Catalogs > All catalogs > Create catalog:
    Name: LandBank Governed Catalog
    Enforce data policies: ON (critical!)
    Create

DAY 1 AFTERNOON — Generate Data and Load Db2

14. Menu > Projects > New project > AI-Ready-Data-LandBank > Create

15. New asset + > Notebook > 01_synthetic_data_generator
    Runtime: Python 3.12 (1 vCPU 2 GB)

16. Run all data generation cells
    USE PHILIPPINE DATA: ph_cities, PhilSys IDs, GCash/Maya

17. Download 3 raw CSV files using download link code

18. Find Db2 Cluster IP:
    OpenShift > Networking > Services > project cpd
    Search db2 > click c-db2oltp-XXXXXXX-db2u > copy Cluster IP

19. Find Db2 password:
    OpenShift > Workloads > Secrets > project cpd
    Search instancepassword > click > Reveal values > copy password

20. In notebook: connect to Db2
    Use Cluster IP, port 50000 (no SSL) or 50001 (with SSL)
    Test both if one fails

21. Create LANDBANK schema

22. Create 3 tables WITH DOUBLE QUOTES around all column names:
    "customer_id" VARCHAR(20) — always use double quotes

23. Load each table ONE at a time and verify count before next table

24. Verify all 3 tables:
    LANDBANK.CUSTOMER_RAW:      5,250 rows
    LANDBANK.LOAN_RAW:          5,000 rows
    LANDBANK.CREDIT_BUREAU_RAW: 5,000 rows

DAY 1 EVENING — DataStage ETL

25. New asset + > DataStage > ETL_LandBank_Cleanse > Create

26. Left panel: search IBM Db2 > drag 3 Db2 connectors to canvas
    Customer_RAW_DB2  -> LANDBANK.CUSTOMER_RAW
    Loan_RAW_DB2      -> LANDBANK.LOAN_RAW
    CreditBureau_RAW_DB2 -> LANDBANK.CREDIT_BUREAU_RAW
    Test connection must show green before saving each

27. Click Load columns in Output tab of each connector

28. Add 3 Transformer stages and connect:
    Customer_RAW_DB2 -> Transformer_1
    Loan_RAW_DB2 -> Transformer_2
    CreditBureau_RAW_DB2 -> Transformer_3

29. Verify Transformer output columns show Link_N.column_name derivations
    No red error icons

30. Add 3 Sequential file stages and connect:
    Transformer_1 -> Sequential_file_1
    Transformer_2 -> Sequential_file_2
    Transformer_3 -> Sequential_file_3

31. Set file paths in each Sequential file:
    Sequential_file_1: /tmp/customer_clean.csv
    Sequential_file_2: /tmp/loan_clean.csv
    Sequential_file_3: /tmp/credit_bureau_clean.csv

32. Settings > Run > Warning limit > No limit

33. Save > Compile > Run
    Expected: 5250 + 5000 + 5000 records exported, status OK

DAY 2 MORNING — IKC Enrichment and Masking

34. Assets > Import assets > upload 3 raw CSV files
35. Publish all 3 to LandBank Governed Catalog

36. For each CSV in project: Data quality tab > Create metadata enrichment
    LandBank Customer Data Enrichment
    LandBank Loan Data Enrichment
    LandBank Credit Bureau Enrichment
    Settings: all objectives except SLA monitoring, Moderate, both categories

37. Assign data classes manually to columns where IKC missed them

38. Create test user group in IBM Software Hub:
    IBM Software Hub > Access Control > User groups
    Name: LandBank Analysts > cpadmin member > Data Engineer + Data Steward

39. Add cpadmin to catalog: Access control > Add user > cpadmin > Viewer

40. Get cpadmin password from OpenShift:
    Workloads > Secrets > cpd > platform-auth-idp-credentials > Reveal

41. Test masking in Chrome Incognito:
    Log in as cpadmin > open catalog > open customer asset
    national_id should show XXXXXXXXXX

42. Run cleaning cells in notebook (remove duplicates, normalize case, fill nulls)
43. Download 3 clean CSV files
44. Publish clean files to catalog
45. Run enrichment on clean files
46. Compare before/after quality scores

DAY 2 AFTERNOON — Features, Model, and watsonx

47. Run feature engineering cells in notebook
48. Download ml_features.csv

49. Run manual model training (Gradient Boosting AUC ~0.56 — expected)

50. Reserve watsonx bundle on TechZone:
    IBM Cloud type (not OpenShift), US East region
    Wait for Ready status

51. IBM Cloud > cloud.ibm.com/resources
    Switch to account: itz-saas-044
    Accept invitation from notification bell

52. Resources > wxd-XXXXXXXX (Databases section) > Open web console
53. Setup wizard: Apache Iceberg, Presto Java, Starter size, iceberg_data checked
54. WAIT 1-2 HOURS — do not close tab, timer may appear frozen

55. If Engines shows 0 after waiting:
    Infrastructure Manager > Add component > IBM Presto > Starter > iceberg_data

56. Data Manager > Create schema: landbank (catalog: iceberg_data)

57. Ingest data 3 times (one file at a time):
    customer_data_clean.csv -> customer_clean
    loan_data_clean.csv -> loan_clean
    credit_bureau_clean.csv -> credit_bureau_clean
    Wait for Finished before next ingestion

58. Query workspace > verify Philippine data with SQL queries

59. IBM Cloud > ws-XXXXXXXX > Launch > IBM watsonx
60. New project: LandBank-AI-Ready-Data > cos service
61. Manage > Services and integrations > Associate wml service (required!)
62. Assets > upload ml_features.csv
63. New asset + > AutoAI experiment
    Name: LandBank Default Prediction AutoAI
    Runtime: wml service
64. Configure: ml_features.csv, no time series, predict default_flag
    Binary classification, positive class: 1, fairness OFF
65. Run experiment — wait 30-45 minutes
66. Save Pipeline 5 (Snap Random Forest Batched, AUC 0.801)
67. Promote to LandBank Production Space
68. Deploy Online: LandBank Default Scoring API, serving name: landbankscoring
69. Wait for Deployed status

70. cloud.ibm.com/iam/apikeys > Create API key
    COPY IMMEDIATELY — shown only once
    NEVER share in chat, email, or GitHub

71. New notebook: 02_realtime_scoring
72. Get IAM token using API key
73. Find space_id and model schema
74. Test: Low risk 16.56% APPROVE, High risk 30.24% REJECT

75. Take all 15 screenshots (see SCREENSHOTS_GUIDE.md)
76. Upload to GitHub repository
77. Record demo video following PRESENTATION_SCRIPT.md
```

### Time Estimates

| Phase | Active Work | Waiting |
|---|---|---|
| TechZone reservation | 10 minutes | 15-30 minutes |
| OpenShift and CP4D setup | 20 minutes | 0 |
| IKC governance | 45 minutes | 0 |
| Data generation in notebook | 15 minutes | 0 |
| Db2 connection and loading | 45 minutes | 0 |
| DataStage ETL flow | 60 minutes | 10 minutes running |
| IKC enrichment and masking | 60 minutes | 30 minutes running |
| Data cleaning and features | 30 minutes | 0 |
| watsonx reservation | 5 minutes | 30 minutes |
| watsonx.data provisioning | 30 minutes | 60-120 minutes |
| watsonx.data ingestion | 15 minutes | 5 minutes |
| AutoAI experiment | 20 minutes | 30-45 minutes |
| Deployment and scoring | 30 minutes | 5 minutes |
| Screenshots and GitHub | 30 minutes | 0 |
| Total active work | About 6 hours | |
| Total wall clock time | About 9-10 hours | |

---

## Chapter 13 — Common Mistakes and How to Avoid Them

### Mistake 1 — Wrong Region

```
Wrong: Japan, Asia Pacific, Singapore
Right: US East, US South

Why: Japan and Asia Pacific have known CP4D installation failures.
     You will wait for hours and end up with a broken environment.
     This is the most time-wasting mistake you can make.
```

### Mistake 2 — Creating Only Governance Rules

```
Wrong: Create governance rule -> masking never works
Right: Create governance rule AND data protection rule

Why: Governance rules are documentation only.
     Data protection rules technically enforce the masking.
     If cpadmin still sees real data, you are missing the data protection rule.
```

### Mistake 3 — DataStage Warning Limit

```
Wrong: Run DataStage with default 100 warning limit
Right: Settings > Run > Warning limit > No limit

Why: Our synthetic data has hundreds of null values that generate warnings.
     The job stops at exactly 100 warnings by default.
     This looks like a failure but is actually just a settings issue.
```

### Mistake 4 — Db2 Column Names Without Double Quotes

```
Wrong:  customer_id VARCHAR(20)     -> stored as CUSTOMER_ID uppercase
Right:  "customer_id" VARCHAR(20)   -> stored as customer_id lowercase

Why: Db2 without quotes stores UPPERCASE column names.
     DataStage queries with lowercase causing SQLCODE=-206.
     You will see: "customer_id" is not valid in the context where it is used.
```

### Mistake 5 — Loading Db2 Tables in a Loop

```
Wrong: for table in tables: load_df_to_db2(conn, df, table)
       (can cause double inserts if the loop runs twice)

Right: Load customer -> verify 5,250 rows
       Load loan     -> verify 5,000 rows
       Load bureau   -> verify 5,000 rows

Why: If you see 10,500 rows instead of 5,250, the data was loaded twice.
     Use TRUNCATE TABLE tablename IMMEDIATE then reload one at a time.
```

### Mistake 6 — Closing watsonx.data Tab During Provisioning

```
Wrong: Close or refresh the tab while provisioning is running
Right: Leave the tab open and wait — do not touch it

Why: The provisioning wizard tracks state in the browser.
     Closing the tab can corrupt the setup process.
     The timer may appear frozen at 4:10 for hours — this is normal.
```

### Mistake 7 — Forgetting to Associate wml Service

```
Wrong: Create AutoAI experiment without associating runtime service
       (Runtime dropdown shows empty)

Right: Manage > Services and integrations > Associate service
       Select wml-XXXXXXXX > Associate
       THEN create AutoAI experiment

Why: Without the wml service associated, the Runtime dropdown is empty
     and you cannot create an AutoAI experiment.
```

### Mistake 8 — Omitting loan_id and customer_id from Scoring Payload

```
Wrong: Send only the 16 feature columns in scoring request
       (HTTP 400: Number of features must match)

Right: Include all 18 fields including loan_id and customer_id first

Why: The AutoAI model was trained on all 18 columns from ml_features.csv.
     The model expects all 18 regardless of whether they are predictive.
```

### Mistake 9 — Sharing API Keys

```
Wrong: Paste API key in chat, email, GitHub, or any public place
Right: Paste directly into notebook only

Why: Anyone with your IBM Cloud API key can:
     - Access your IBM Cloud account
     - Use paid watsonx services
     - Incur charges on your account
     Delete and regenerate any key that was accidentally shared.
```

### Mistake 10 — Using Non-Philippine Data

```
Wrong: Jakarta, Surabaya, Bandung (Indonesian cities)
Right: Manila, Cebu, Davao, Quezon City (Philippine cities)

Why: Land Bank is Land Bank of the PHILIPPINES.
     The demo data must represent actual Land Bank customers.
     Also use PhilSys 16-digit national IDs not 13-digit Indonesian IDs.
     Use GCash and Maya not other payment apps.
```

---

## Chapter 14 — Vocabulary Cheat Sheet

| Term | Simple Explanation |
|---|---|
| AI-Ready Data | Data that is clean, governed, and structured for AI to learn from |
| ETL | Extract Transform Load — moving and cleaning data between systems |
| IKC | IBM Knowledge Catalog — the governance tool inside CP4D |
| Data Governance | Rules and processes controlling how data is managed and protected |
| PII | Personally Identifiable Information — data that can identify a real person |
| Data Masking | Hiding sensitive values so non-authorized users see XXXXXXXXXX |
| Business Term | Official agreed definition of a concept across the organization |
| Data Class | A label identifying what type of information a column contains |
| Governance Rule | Document saying what SHOULD happen — no technical enforcement |
| Data Protection Rule | Technical rule that ACTUALLY enforces masking |
| Feature Engineering | Creating new meaningful columns from raw data for AI models |
| AUC-ROC | Score from 0 to 1 measuring how well a model distinguishes classes |
| AutoAI | watsonx.ai tool that automatically tests many ML algorithms |
| Apache Iceberg | Open source table format used in modern data lakes |
| Presto | SQL query engine for data lakes |
| NPL | Non-Performing Loan — no payment for 90 or more days |
| DPD | Days Past Due — days since last scheduled payment was missed |
| PhilSys | Philippine national identification system — 16-digit ID |
| GCash | Philippine digital wallet operated by Globe Telecom |
| Maya | Philippine digital wallet formerly known as PayMaya |
| CP4D | IBM Cloud Pak for Data — platform containing all data and AI tools |
| OpenShift | IBM's container platform that runs CP4D |
| TechZone | IBM's demo environment reservation system for IBMers |
| Cluster IP | Internal IP address of a service inside OpenShift |
| Sentinel Value | A special invalid value used as a placeholder — like -999 for loan amount |

---

## Chapter 15 — How to Explain This Project

### In 30 Seconds

"We built an AI system for Land Bank Philippines to predict whether a
loan customer will default on their payments. Using IBM Cloud Pak for
Data and watsonx, we built a pipeline that governs and protects sensitive
data with IKC, ingests raw data into Db2, cleans it with DataStage ETL,
stores it in watsonx.data, trains a model with AutoAI at 0.801 AUC,
and scores new applications in real time — returning instant approve or
reject decisions to replace the old monthly static credit scoring."

### In 2 Minutes (For Your Manager)

"The AI Ready Data project demonstrates a complete loan default prediction
pipeline for Land Bank Philippines.

The business problem is that Land Bank's risk models are outdated — they
rely only on static credit scores that update monthly, so they react to
defaults instead of predicting them.

We solved this in two IBM environments. In Environment 1 on CP4D, we set
up full data governance using IBM Knowledge Catalog — defining business
terms like NPL and Default Flag, classifying sensitive columns like
National ID, and creating data protection rules that mask sensitive
information for non-admin users. We verified this is working.

We also ingested 15,250 Philippine banking records into Db2 and built a
DataStage ETL pipeline with three parallel flows reading from Db2 and
producing clean output files. After ETL, employment status data quality
improved from 54.9 to 84.9 percent — a 30 percent improvement.

In Environment 2 on IBM Cloud, we loaded the clean governed data into
watsonx.data as Apache Iceberg tables, verified it with SQL queries
showing Philippine city distribution, then ran watsonx.ai AutoAI which
automatically tested 10 algorithms and found Snap Random Forest at 0.801
AUC — 43 percent better than our manual baseline.

The model is deployed as a REST API. A low-risk customer with credit
score 750 and zero days past due gets 16.56 percent default probability
and is approved. A high-risk customer with credit score 300 and 180
days past due gets 30.24 percent and is rejected. This is real-time
AI-powered credit decisioning replacing the old monthly batch process."

---

*Intern Learning Guide — AI Ready Data Project — Land Bank Philippines*
*Written by: Jan Christopher Robin Barria — IBM Philippines — April 2026*
*For: Future IBM Philippines Interns doing the same project*
