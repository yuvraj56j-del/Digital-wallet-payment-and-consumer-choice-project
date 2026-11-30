# Digital-wallet-payment-and-consumer-choice-project
Analyze a dataset on AI generated digital wallet transactions dataset of Kenya to understand what customers spend on, how they spend, where and when they pay, and where payments fail. The aim is to recommend ways to improve the wallet experience.

# Project 06: Digital Wallet Transactions and Consumer Habits

DSA 1080A Programming for Data Science | Future Data Lab group project
**Group:** 06 | **Repository:** https://github.com/yuvraj56j-del/Digital-wallet-payment-and-consumer-choice-project

## Project overview
We analysed a synthetic 2025 digital wallet transactions dataset of Kenya to understand what customers spend on, how, where and when they pay, and where payments fail. The work uses Python, Pandas and Matplotlib only.

**Specific objectives**
1. Identify the spending categories, customer segments and regions that account for most transaction value.
2. Describe how transaction volume and value change over time (month, weekday, hour).
3. Compare payment channels and regions by failure, pending and reversal rates.

**Research questions**
1. Which merchant categories account for the largest share of total spending in KES?
2. Which customer segments have the highest median transaction value?
3. Which regions record the most transactions, and which have the highest average value?
4. How do total monthly transaction value and transaction count change across 2025?
5. Which weekday and which hour of the day are the busiest?
6. Which payment channels have the highest failure rate?
7. Which regions have the highest failure rate?

*Question numbers follow the notebooks. Our proposal listed the same seven questions in a different order, so Question 3 (weekday and hour) is Question 5 here, Question 4 (channel failure rate) is Question 6, Question 5 (regions) is Question 3 and Question 6 (monthly trend) is Question 4.*

## Key findings

1. **Spend is concentrated in a few categories.** Shopping (21.6%) and Travel (15.0%) take 36.6% of spend. Travel has only 423 payments but a median of KES 7,034, against KES 276 for Transport.
2. **Activity is concentrated in Nairobi and Mombasa but is otherwise steady.** Nairobi has 31.6% of transactions, and Nairobi plus Mombasa 45.8%. Monthly activity is flat, and weekdays and hours are nearly even.
3. **Typical payments are small, and failures are rare.** The median payment is KES 1,011, and 73.1% of payments are under KES 2,000. The overall failure rate is 3.45%; by channel it ranges from 3.05% to 3.91%. By region, it ranges from 2.28% (Nakuru) to 4.44% (Kiambu), based on only 15 to 200 failed payments per region.

**Team Members**
| No. | Full Name | Student ID |
| --- | --- | --- |
| 1. | Yuvraj Rajankumar Thorat | 202604918 |
| 2. | Godwinfrey Mwema Gathiru | 202609294 |
| 3. | Nduta Gathigi | 202616126 |
| 4. | Morris Muhia | 202618102 |
| 5. | Ismail Hassan | 202606767 |
| 6. | Jediel Njagi Wambura | 2026014700 |

**Dataset Provenance**

This project uses a synthetic, AI-generated dataset that was created for educational purposes and approved by the lecturer. The dataset does not contain real personal or financial data.

For detailed information about the dataset source and generation process, see: https://github.com/yuvraj56j-del/Digital-wallet-payment-and-consumer-choice-project/blob/main/data/DATA_SOURCE.md

## Installation

```bash
git clone https://github.com/yuvraj56j-del/Digital-wallet-payment-and-consumer-choice-project.git
cd Digital-wallet-payment-and-consumer-choice-project
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
## Folder Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── DATA_SOURCE.md
│   ├── raw/
│   │   └── digital_payment_transactions_dirty.xlsx
│   └── processed/
│       └── digital_payment_transactions_cleaned.csv
├── docs/
│   ├── cleaning_log.md
│   ├── data_dictionary.md
│   ├── dataset_schema.md
│   └── quality_audit.md
├── notebooks/
│   ├── 01_foundations.ipynb
│   ├── 02_exploration.ipynb
│   ├── 03_cleaning_analysis.ipynb
│   └── 04_visualization.ipynb
├── presentation/
│   └── final_slides.pdf
├── report/
│   ├── Group06_Proposal.pdf
│   ├── findings_summary.md
│   └── final_report.pdf
└── visuals/
    ├── week1.proof.data.png
    ├── week3_work/
    │   ├── week3_before_after.png
    │   ├── week3_size_proof.png
    │   └── week3_validation.png
    └── week4_work/
        ├── fig1_transactions_vs_spend_by_region.png
        ├── fig2_amount_distribution.png
        ├── fig3_monthly_trend.png
        ├── fig4_category_share_of_spend.png
        └── fig5_amount_by_category_boxplot.png
```

## Execution Steps

Run the notebooks from inside the `notebooks/` folder in the following order:

1. `01_foundations.ipynb`
2. `02_exploration.ipynb`
3. `03_cleaning_analysis.ipynb`
   - Creates:
     `data/processed/digital_payment_transactions_cleaned.csv`
4. `04_visualization.ipynb`
   - Uses the cleaned dataset
   - Saves charts to the `visuals/` folder

## Project Progress

| Week | Focus | Deliverables | Status |
|---|---|---|---|
| 1 | Problem definition, data acquisition, GitHub setup | Proposal, objectives and research questions, dataset source notes, `01_foundations.ipynb`, dataset schema | Done |
| 2 | Inspect, validate and profile the dataset | `02_exploration.ipynb`, data dictionary, quality audit table | Done |
| 3 | Cleaning and first analysis | | In progress |

**Week 1: Problem definition, data acquisition and repository setup** (each member committed their own files)

| Member | Contribution | Files |
|---|---|---|
| Yuvraj | Created the repository and the initial `README.md` | `README.md` |
| Morris | Created the 01 notebook and uploaded the Week 1 row/column screenshot | `notebooks/01_foundations.ipynb`, `visuals/week1.proof.data.png` |
| Godwinfrey | Wrote and uploaded the group proposal; added the raw dataset to the repository | `report/Group06_Proposal.pdf`, `data/raw/digital_payment_transactions_dirty.xlsx` |
| Nduta | Created and uploaded the dataset schema | `docs/dataset_schema.md` |
| Ismail | Created and uploaded the data source file | `data/DATA_SOURCE.md` |


**Week 2: Inspection, validation and quality audit** (worked on jointly; pushed through Yuvraj's account, apart from Morris's own pushes of the 20 November notebook update and the `docs/` reorganisation)

| Member | Contribution | Files |
|---|---|---|
| Yuvraj | Started the 02 notebook: data loading and first-look inspection functions; pushed the deliverables | `notebooks/02_exploration.ipynb` (sections 1-2), `README.md` |
| Morris | Added the reusable functions and the missing-values handling in the 02 notebook; wrote the data dictionary | `notebooks/02_exploration.ipynb` (sections 3-5), `docs/data_dictionary.md` |
| Godwinfrey | Added the duplicates and invalid numeric range checks | `notebooks/02_exploration.ipynb` (sections 6-7) |
| Ismail | Added the inconsistent-category checks and the timestamp/date parsing | `notebooks/02_exploration.ipynb` (sections 8-9) |
| Nduta | Wrote the quality audit table, the initial observations and the potential data-quality issues | `docs/quality_audit.md`, `notebooks/02_exploration.ipynb` (sections 10 onward) |

*Jediel joined the group at the start of Week 3, so he has no Week 1 or Week 2 tasks.*

## Data Inspection and Quality Audit

**What we did**
- Loaded the raw dataset with Pandas and inspected it using `head()`, `tail()`, `shape`, `info()`, `dtypes` and `describe()`.
- Wrote reusable functions (`validate_columns()`, `summarize_missingness()`, `summarize_categories()`) to check the data.
- Built a data dictionary covering all 10 columns (type, meaning, valid values, expected missing values).
- Built a quality audit table listing each problem, how many rows it affects and how we plan to fix it.
- The source data was not changed in Week 2. Cleaning starts in Week 3.

### What we learned about the data
- **Size:** the file holds 18,000 transactions across 10 columns, which is above the project minimum of 15,000 rows and 10 columns.
- **Data types:** nine columns are stored as plain text. `amount` shows as `object` because 14 of its entries are not real numbers, and `timestamp` is text instead of a proper date.
- **Missing values:** every column except `transaction_id` has some blanks, adding up to 1,330 empty cells. The most affected columns are `customer_segment` (1.50%) and `payment_channel` (1.34%).
- **Amount distribution:** the typical (median) amount is about KES 1,008, yet the average is about KES 281,806. Five placeholder-sized entries of 999,999,999 are responsible for the gap.
- **Early patterns (before cleaning):** Mobile Wallet is the most common channel (33.3% of rows), Nairobi the most common region (30.8%), and 90.1% of transactions are marked Successful. These shares may shift slightly once spelling variants are merged.

### Problems we need to fix
1. **Messy category labels:** `merchant_category` contains 32 different labels, although only 13 categories are intended. The extras are differences in capitalisation, spacing and spelling. Left as they are, they would split real categories into several smaller groups.
2. **Unusable amounts:** 14 text entries, 15 negative values, 7 zeros and the five 999,999,999 entries would throw off totals and averages.
3. **Time and ID problems:** 22 timestamps cannot be read as dates, and 35 transaction IDs are repeated across transactions with different details. This weakens any time-based analysis and means IDs cannot be treated as unique.

**Where to find the evidence**
- Notebook: https://github.com/yuvraj56j-del/Digital-wallet-payment-and-consumer-choice-project/blob/main/notebooks/02_exploration.ipynb
- Data dictionary: https://github.com/yuvraj56j-del/Digital-wallet-payment-and-consumer-choice-project/blob/main/docs/data_dictionary.md
- Quality audit: https://github.com/yuvraj56j-del/Digital-wallet-payment-and-consumer-choice-project/blob/main/docs/quality_audit.md

**Week 3: Cleaning and first analysis** (divided by notebook section and completed jointly; first versions pushed through Morris's account, with the cleaning log drafted by all and finalised by Nduta)

| Member | Contribution | Files |
|---|---|---|
| Yuvraj | Member 1 and 7 sections: setup, helper functions, cleaning plan and Questions 5 to 7 | `notebooks/03_cleaning_analysis.ipynb` |
| Ismail | Member 2 section: missing values and duplicates | `notebooks/03_cleaning_analysis.ipynb` |
| Morris | Member 4 section (amounts); pushed the Week 3 deliverables | `notebooks/03_cleaning_analysis.ipynb`, `data/processed/digital_payment_transactions_cleaned.csv` |
| Godwinfrey | Member 4 section (timestamps and date columns) | `notebooks/03_cleaning_analysis.ipynb` |
| Nduta | Member 5 section (save and validate, before/after summary); finalised the cleaning log | `notebooks/03_cleaning_analysis.ipynb`, `docs/cleaning_log.md` |
| Jediel | Member 6 section: Questions 1 to 4 (spending by category, segment, region and month) | `notebooks/03_cleaning_analysis.ipynb` |

**What we did**
- Cleaned a copy of the raw data (the raw file is never changed) and saved it to `data/processed/digital_payment_transactions_cleaned.csv`: 18,000 rows x 17 columns, above the 15,000 x 10 minimum.
- Recorded every cleaning decision and its reason in `docs/cleaning_log.md`.
- Flagged repeated IDs, invalid amounts and outliers instead of deleting them. No rows were dropped.
- Answered seven analytical questions, each with a result table and an interpretation.

**Before / after cleaning**

| Measure | Before | After |
|---|---|---|
| Rows | 18,000 | 18,000 (100% retained) |
| Null cells (10 original columns) | 1,330 | 221 |
| Blanks labelled "Unknown" | 0 | 993 |
| Fully duplicated rows | 0 | 0 |
| Repeated transaction IDs | 35 | 35 (flagged, kept) |
| Fields corrected | 0 | 1,780 |

**Files**
- Notebook: `notebooks/03_cleaning_analysis.ipynb`
- Cleaning log: `docs/cleaning_log.md`
- Processed dataset: `data/processed/digital_payment_transactions_cleaned.csv`

**Week 4: Visualisation and findings** (worked on jointly; pushed through Yuvraj's account)

| Member | Contribution | Files |
|---|---|---|
| Yuvraj | Completed Parts 1, 2 and 5 of the visualisation and analysis work, and pushed it to the repository | `notebooks/04_visualization.ipynb`, `report/findings_summary.md` |
| Morris | Completed all remaining charts and visual deliverables | `notebooks/04_visualization.ipynb`, `visuals/week4_work/` |

**Week 5: Reproduce, document, submit and defend**

| Member | Contribution | Files |
|---|---|---|
| Yuvraj | Finalised and updated the README | `README.md` |
| Morris | Uploaded the final report PDF and drafted the final presentation slides | `report/final_report.pdf`, `presentation/final_slides.pdf` 

