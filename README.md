# 🏦 Financial Transaction & Risk Analytics (Banking EDA & Hypothesis Testing)

![Python](https://shields.io)
![Pandas](https://shields.io)
![SciPy](https://shields.io)
![Matplotlib](https://shields.io)

## 📌 Project Overview
This project performs an end-to-end **Exploratory Data Analysis (EDA), Customer Profiling, Anomaly Detection, and Statistical Hypothesis Testing** on **800 banking transactions** across **194 accounts** and **190 unique customers** (`jp_morgan.csv`, Jan 2023 – Jun 2024).

The objective is to uncover cash-flow trends, segment customers by liquidity and transaction behavior, flag high-risk accounts (overdrafts, large withdrawals, dormancy), and validate business assumptions using inferential statistics.

---

## 📊 Executive Summary & Key Metrics
* **Dataset Scale:** `800 Transactions` | `194 Unique Accounts` | `190 Customers` | `4 Firms & 4 Regions`
* **Cash Flow Totals:**
  * **Total Credits (Deposits):** `$10,724,889.37` (`$8.29M` in 2023 | `$2.43M` in H1 2024)
  * **Total Debits (Withdrawals/Payments/Transfers):** `$30,984,030.40` (`$21.78M` in 2023 | `$9.20M` in H1 2024)
  * **Net Transaction Volume:** `-$20,259,141.03` (Net outflow driven by higher debit activity across Loan/Current accounts)
* **Balance & Transaction Benchmarks:**
  * **Mean Transaction Amount:** `$51,086.62` (Median: `$50,307.22`)
  * **Mean Account Balance:** `$74,528.01` (Median: `$73,736.44`)

---

## 🛠️ Project Workflow & Methodology

### Task 1: Data Cleaning & Standardization
* **Currency & Numeric Sanitization:** Built custom regex parsers (`clean_numeric` & `to_number`) to strip currency symbols (`$`, `₹`), handle accounting negatives `(500) -> -500`, and scale suffixes (`K`, `M`, `B`).
* **Date Validation:** Verified `100%` adherence (`800/800 rows`) to `dd-mm-yyyy` format, converted to `datetime64`, and confirmed zero invalid or future dates (`2023-01-02` to `2024-06-22`).
* **Categorical Standardization:** Normalized `AccountType` (*Current: 203, Savings: 202, Loan: 200, Credit: 195*) and `TransactionType` (*Withdrawal: 218, Payment: 205, Deposit: 195, Transfer: 182*) with `0` invalid entries.

### Task 2: Descriptive & Dormancy Analysis
* **Monthly & Yearly Cash Flow:** Tracked credit vs. debit trends over 18 months. Peak outflow occurred in **March 2024** (`-$1.92M` net), while the lowest net outflow was in **August 2023** (`-$410.6K`).
* **Account Performance Ranking:** Identified top net-inflow accounts led by **`ACC54589`** (`+$225,122.50`) and highest net-outflow accounts led by **`ACC18140`** (`-$458,219.21`).
* **Dormancy Detection (`>= 2 Months` Inactivity Gap):**
  * **Dormant/Inactive Accounts:** `164` accounts (`84.5%`) had at least one gap of ≥ 2 months between consecutive transactions (Max gap: `498 days` on `ACC61827`).
  * **Active Accounts:** `18` accounts (`9.3%`) maintained consistent activity without 2-month lapses.
  * **Single-Transaction Accounts:** `12` accounts (`6.2%`).

### Task 3: Customer & Account Profiling (With Clear Rubrics)
1. **Activity Level Segmentation** *(Rubric: Low ≤ 3, Medium 4--5, High ≥ 6 transactions)*:
   * **Low Activity:** `85` accounts (Avg: `2.32` txns)
   * **Medium Activity:** `65` accounts (Avg: `4.48` txns)
   * **High Activity:** `44` accounts (Avg: `7.09` txns)
2. **2×2 Customer Liquidity Matrix** *(Rubric: Split by Median Avg Balance `$73,225.47` & Median Volume `$212,047.10`)*:
   * **High Balance / High Volume:** `51` customers (Avg Balance: `$85,715` | Avg Volume: `$318,160`)
   * **High Balance / Low Volume:** `44` customers (Avg Balance: `$88,881` | Avg Volume: `$125,449`)
   * **Low Balance / High Volume:** `44` customers (Avg Balance: `$63,811` | Avg Volume: `$303,676`)
   * **Low Balance / Low Volume:** `51` customers (Avg Balance: `$58,207` | Avg Volume: `$129,436`)
3. **Specialized Risk & Value Profiles:**
   * **High-Net Inflow** *(Top 10%, ≥ \$50,229.89)*: `20` accounts (Avg Net Inflow: `+$100,890.81`).
   * **High-Frequency Low-Balance** *(High Activity & Balance < Median)*: `22` accounts (Avg Net Inflow: `-$109,660.96`).
   * **Negative / Near-Zero Balance** *(Min Balance < \$5,000)*: `15` accounts (lowest balance: `-$13,812.69` on `ACC50817`).

### Task 4: Financial Risk, Volatility & Anomaly Detection
* **Large Withdrawals & Overdraft Tracking:**
  * Flagged `55` large withdrawals (≥ 75th percentile threshold of `$70,169.62`) and `10` overdraft events (`AccountBalance < 0`).
  * **16 Flagged Accounts:** `1` account triggered **Both** flags (`ACC57700`), `6` had **Frequent Large Withdrawals** (≥ 2), and `9` experienced **Overdrafts**.
* **Balance Volatility (Coefficient of Variation):**
  * Calculated `CV = StdBalance / MeanBalance` across `182` multi-transaction accounts (Mean CV: `0.435`, Median CV: `0.391`). Most volatile account: **`ACC49774`** (`CV = 1.43`).
* **IQR Outlier Detection:**
  * Detected **`23` anomalous transactions (`2.88%`)**: `10` in `TransactionAmount` (outside `-$23.8K` to `$126.6K`) and `13` in `AccountBalance` (outside `-$9.5K` to `$158.6K`).
* **Customer Suspicion Scoring** *(Composite score from Anomalies, Overdrafts, and Frequent Large Withdrawals)*:
  * **High Suspicion (`Score >= 2`):** `6` customers (`CUST7395` scored `3/3`).
  * **Watchlist (`Score == 1`):** `25` customers | **Normal (`Score == 0`):** `159` customers.

### Task 5: Exploratory Visualizations
Built a 9-chart visual suite covering numeric distributions, categorical breakdowns, box plots by account/transaction type, monthly credit vs. debit trends, regional comparisons, correlation heatmaps, IQR anomaly scatter plots, customer segment dashboards, and Top/Bottom 10 net-inflow rankings.

### Task 6: Statistical Hypothesis Testing (α = 0.05)

| Test | Hypothesis | Statistical Method | Test Statistic | p-value | Conclusion |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Test 1** | Do **High-Volume accounts** have a statistically higher average balance than Low-Volume accounts? | One-sided **Welch’s t-test** | `t = -0.2121` | `0.5839` | **Fail to Reject H₀:** High-volume accounts (`$74,480`) do not hold higher balances than low-volume accounts (`$75,042`). |
| **Test 2** | Does **Average Risk Score** differ significantly across the 4 Customer Liquidity Segments? | **One-Way ANOVA** | `F = 2.3116` | `0.0776` | **Fail to Reject H₀:** Risk scores (`0.43` to `0.51`) show no statistically significant difference across segments at α = 0.05. |

---

## 💡 Key Business Recommendations
1. **Immediate Audit of High-Suspicion Customers:** Prioritize compliance reviews for the **6 High-Suspicion customers** (especially `CUST7395` and `ACC57700`) exhibiting simultaneous overdrafts, IQR anomalies, and repeated large withdrawals.
2. **Re-engagement Campaigns for Dormant Accounts:** With **84.5% of accounts** showing a ≥ 2-month inactivity gap, implement automated 45-day nudges and personalized credit incentives to improve retention.
3. **Liquidity Alerts for High-Frequency Low-Balance Users:** Offer automated low-balance alerts and overdraft protection buffers to the **22 High-Frequency Low-Balance accounts** to prevent negative balance cascades.

---

## 📂 Repository Structure
```text
├── data/
│   ├── jp_morgan.csv                                               # Raw transactional dataset (800 rows, 15 columns)
│   ├── notebooks/
│   └── Financial Risk Analysis with Python- JP Morgan.ipynb        # Complete Jupyter Notebook with code, charts & tests
└── README.md                                                       # Project documentation & findings
```

---
