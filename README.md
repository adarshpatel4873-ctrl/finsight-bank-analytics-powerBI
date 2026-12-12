# FinSight – Finance Analyses (Power BI Dashboard)

An interactive Power BI report that analyses bank transaction data across customers, merchants, channels and time. It tracks transaction value, fees and tax, with year-over-year comparisons, and lets you slice the data by year, customer occupation and merchant category. A companion slide deck summarises the findings and strategy.

**Dashboard title:** Finance Analyses
**Currency:** INR
**Data period:** 01 Jan 2023 – 30 Apr 2026
## Dashboard Preview

![Overview Analyses](Dashboard_overview.png)


## Project Structure

```
finsight-bank-analytics/
├── finsing_bank_powerBI.pbix                 # Power BI report
├── finsing_bank_powerBI.pdf                  # PDF preview of both report pages
├── FinSight_Strategic_Business_slides.pdf    # Strategy deck (PDF)
├── FinSight_Strategic_Business_slides.html   # Strategy deck (HTML)
├── data/
│   ├── customers.csv
│   └── finance_transactions.csv
└── README.md
```

---

## Report Pages

### 1. Overview Analyses
| Visual | What it shows |
|---|---|
| KPI cards (5) | Total Amount, Total Transactions, Total Fee, Total Tax, Avg Transaction Value, each with a YoY % vs previous year |
| Dynamic metric card | Title and selected year, driven by the Dynamic Metric slicer |
| Area chart | Amount by month |
| Donut chart | Amount by transaction status (Success / Failed / Pending) |
| Bar chart | Amount by customer segment (Retail, Premium, SME, Corporate, Wealth) |
| Bar chart | Amount by customer state |
| Table | Transaction Type Analyses: amount, fee, tax and count per transaction type, with colour gradients |
| Donut chart | Amount by gender |

### 2. Transaction
KPI cards plus a detailed transaction-level table (customer, transaction ID, date, type, status, segment, fee, tax, amount).

### Slicers and navigation
- **Slicers:** Year, Dynamic Metric (Total Amount / Total Fee / Total Tax), Occupation, Merchant Category
- **Page navigator** in the left sidebar
- **Theme:** Fluent 2 base theme with a purple (#744EC2) accent

---

## Data Model

| Table | Type | Rows | Description |
|---|---|---|---|
| `finance_transactions` | Fact | 50,000 | Transactions: ID, date, account, customer, type, channel, merchant category, amount, fee, tax, currency, status, fraud flag, risk score, reference number |
| `customers` | Dimension | 5,000 | Customer name, gender, date of birth, city, state, occupation, segment, annual income, join date |
| `Calender` | Date table | 1,216 days | Date, Year, Month, Month No; used for time intelligence |
| `Dynamic Metric` | Field parameter | 3 | Lets the user switch the chart metric between Amount, Fee and Tax |

**Relationship:** `finance_transactions[customer_id]` → `customers[customer_id]` (many-to-one, single direction).
The time-intelligence measures expect `Calender[Date]` to be related to the transaction date.

### Key DAX Measures
| Measure | Logic |
|---|---|
| Total Amount | `SUM(finance_transactions[amount])` |
| Total Transactions | `COUNT(finance_transactions[account_id])` |
| Avg Transaction Value | `AVERAGE(finance_transactions[amount])` |
| Total Fee / Total Tax | `SUM` of `fee_amount` / `tax_amount` |
| PY Amount (and PY Transaction, PY AVG Transaction, PY Fees, PY Tax) | `CALCULATE([measure], SAMEPERIODLASTYEAR(Calender[Date]))` |
| YoY / YoY % (for each metric) | Current minus prior year; `DIVIDE(YoY, PY)` |
| Selected Year | `SELECTEDVALUE(Calender[Year])` |
| Selected Dynamic Measure | `SELECTEDVALUE('Dynamic Metric'[Dynamic Metric])` |
| Dashboard Title | `"Finance Analyses"` |

---

## Headline Numbers (no slicers applied)

| Metric | Value |
|---|---|
| Total Amount | 455.53M |
| Total Transactions | 50,000 |
| Total Fee | 726.24K |
| Total Tax | 130.74K |
| Avg Transaction Value | 9.11K |
| Transaction status (by amount) | Success 85.4% · Failed 10.4% · Pending 4.2% |
| Gender split | Female 51.7% · Male 48.3% |
| Top state | Maharashtra (68.29M) |
| Top segment | Retail (248.08M) |

---

## Strategy Deck
`FinSight_Strategic_Business_slides` is an 8-slide business review built on the dashboard figures. Its key points:
- **Retail** drives volume, at 248.08M, about 1.2x all other segments combined.
- **Maharashtra, Karnataka and Gujarat** account for about 171M (37.6%) of total volume.
- **Failed transactions** are 10.4% of value, a major source of fee leakage.
- Recommended actions: scale Retail, diversify beyond the top three states, and reduce payment failures.

---

## How to Use
1. Open `finsing_bank_powerBI.pbix` in **Power BI Desktop**.
2. Use the **Year** slicer to compare a single year against the previous one. The YoY % figures only make sense with one year selected.
3. Use **Dynamic Metric** to switch the charts between Amount, Fee and Tax.
4. Filter by **Occupation** or **Merchant Category** to drill into a customer group.
5. Click a chart element (for example a status slice or a state bar) to cross-filter the other visuals.

---

## Source Data
Raw files: `customers.csv` and `finance_transactions.csv` (dates in `dd-mm-yyyy` format).

---

## Known Issues and Notes
- **Chart titles:** the status donut and the customer-segment bar are both titled "Total Amount By Month". Rename them to match their content.
- **Duplicate measure:** `Tatal Amount` (typo) duplicates `Total Amount`. It can be deleted.
- **Raw CSV quality:** `finance_transactions.csv` has 50,069 rows against 50,000 in the model, including roughly 68 exact duplicate rows, some blank cells, lowercase `inr` values and negative amounts. Clean these before reloading.
- **Column naming:** the customer CSV uses `fisrt_name` (sic) and `second_name`; the model shows a combined `customer_name`.
- **YoY with no year selected:** the cards compare the full date range against the same window a year earlier, so the percentages look inflated (about +43%).
- **Deck wording:** the deck refers to "FY25" although the data runs to April 2026, and its 10.4% failure rate is by value (by transaction count it is about 10.2%).
- **Power Query steps** (data cleaning and transformations) are not documented here.

---

## Tools
Power BI Desktop · DAX · Field Parameters · Fluent 2 theme · HTML/CSS
