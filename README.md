# 🏦 Bank Loan Portfolio & Credit Risk Analysis (Python + Power BI)

An end-to-end financial analytics project analyzing **38,576 bank loan records** to evaluate portfolio performance, borrower default risk, geographic exposure, and net recovery profitability. Built using **Python (Pandas, NumPy)** for data cleaning and feature engineering, and **Microsoft Power BI (DAX)** for a 3-page dark-mode executive dashboard.

---

## 📊 Dashboard Preview

### 1. Executive Summary
![Executive Summary](screenshots/01_executive_summary.png)

### 2. Portfolio & Geographic Trends
![Portfolio & Geo Trends](screenshots/02_portfolio_geo_trends.png)

### 3. Granular Loan Details Ledger
![Loan Details](screenshots/03_loan_details.png)

---

## 🎯 Business Objectives & Key Questions Answered
1. **Portfolio Health:** What are the total loan applications, total funded amount, total amount received, and net recovery across Good vs. Bad loans?
2. **Verification Paradox:** Does income verification actually reduce default rates, or do higher-risk loan amounts drive verified defaults?
3. **Credit Grade Profitability:** How do net recovery and default rates shift from Grade A to Grade G?
4. **Borrower Stress & Stability:** How do Debt-to-Income (DTI) bands, annual income groups, and employment tenure impact loan repayment?
5. **Seasonality & Geographic Risk:** Which months show peak loan disbursements, and which US states carry the highest default risk?

---

## 🛠️ Tech Stack & Workflow

### Phase 1: Data Cleaning & Feature Engineering (`Python`)
* **Libraries:** `Pandas`, `NumPy`
* **Cleaning:** Handled missing values in `emp_title` and `emp_length`, standardized date columns (`issue_date`, `last_payment_date`), removed whitespace, and verified duplicate-free records across **38,576 rows**.
* **Feature Engineering:**
  * `loan_category`: Classified `Fully Paid` and `Current` as **Good Loan**, and `Charged Off` as **Bad Loan**.
  * `net_recovery`: Calculated net profit/loss (`total_payment - loan_amount`).
  * `dti_risk_band` & `income_group`: Segmented borrowers into Low/Moderate/High DTI bands and income brackets.
  * `emp_length_years` & `term_months`: Extracted numeric tenure and loan term values for chronological sorting.

### Phase 2: Data Modeling & DAX Measures (`Power BI`)
* Built a dedicated `Dim_Date` calendar table for Time Intelligence calculations (**MTD**, **PMTD**, and **MoM %** growth).
* Created custom DAX KPIs:
  * **Total Loan Applications:** `38,576` (`39K`) | **MTD:** `4,314` (`+6.91% MoM`)
  * **Total Funded Amount:** `$435.8M` (`$436M`) | **MTD:** `$54.0M` (`+13.04% MoM`)
  * **Total Amount Received:** `$473.1M` (`$473M`) | **MTD:** `$58.1M` (`+15.84% MoM`)
  * **Net Recovery:** `+$37.3M` (`$37M`) | **Good Loans:** `86.18%` | **Bad Loans:** `13.82%`
  * **Avg Interest Rate:** `12.05%` | **Avg DTI:** `13.33%`

---

## 💡 Key Analytical Insights
* **Strong Overall Portfolio:** **86.18%** of loans are Good Loans, generating **$37M+ in net positive recovery** despite charge-offs.
* **The Verification Paradox:** Verified loans carry the highest funded volume (**$197M**) and highest default rate (**16.78%**) compared to Not Verified loans (**12.24%**), as larger/riskier loan applications undergo stricter manual verification.
* **Grade-Level Risk Escalation:** Default rates climb sharply from **5.78% (Grade A)** to **31.31% (Grade G)**, while Grades **B, C, and D** contribute the highest net recovery volume.
* **Seasonality & Purpose:** Loan disbursements grow steadily through the year, peaking in **December ($54M)**, with **Debt Consolidation ($252M)** accounting for over half of total funded volume.

---

## 📂 Repository Structure
```text
├── data/               # Raw and Python-cleaned bank loan datasets
├── notebook/           # Jupyter Notebook for cleaning & feature engineering
├── powerbi/            # Interactive Power BI (.pbix) dashboard file
├── screenshots/        # High-resolution previews of all 3 dashboard pages
└── README.md           # Project documentation & insights
