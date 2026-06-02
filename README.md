# fintech-data-analysis
This is my second Data Analyst Project
Author - Rajib Maity


# 📈 Stock Market Analysis Dashboard
### Data Analyst Internship Capstone — Cohort 2026

A full-stack financial analytics project covering data cleaning, EDA, SQL analysis, a REST API, and an interactive dashboard — built on 3 years of NSE stock and mutual fund data.

---

## 🗂 Project Structure

```
stock-dashboard/
├── data/
│   ├── raw/                    # Original unclean CSVs (stocks, MF NAV)
│   └── processed/              # Clean CSVs, charts (PNG), SQLite DB
├── notebooks/
│   ├── 01_data_cleaning.ipynb  # Pandas cleaning walkthrough
│   ├── 02_eda.ipynb            # 7-chart EDA with insights
│   └── 03_sql_analysis.ipynb  # 6 SQL business queries
├── app/
│   ├── app.py                  # Flask API (8 endpoints)
│   └── templates/
│       └── dashboard.html      # Plotly.js interactive dashboard
├── generate_data.py            # Synthetic data generator (GBM model)
├── run.py                      # One-command startup script
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start

```bash
# 1. Clone and install dependencies
git clone https://github.com/YOUR_USERNAME/stock-dashboard
cd stock-dashboard
pip install -r requirements.txt

# 2. Run everything (data pipeline + dashboard)
python run.py

# 3. Open in browser
# http://127.0.0.1:5000
```

---

## 📊 Dataset

| Source | Description | Period |
|---|---|---|
| `yfinance` (simulated) | OHLCV data for RELIANCE, TCS, INFY, HDFCBANK, ICICIBANK | Jan 2022 – Dec 2024 |
| AMFI API (simulated) | Daily NAV for 5 mutual funds across categories | Jan 2022 – Dec 2024 |

**Raw data quality issues introduced for cleaning practice:**
- ~140 NaN values (simulating market holiday gaps)
- 10 duplicate rows
- 5 price outliers (10× normal price — data feed errors)
- 12 MF NAV values stored as strings with trailing commas

---

## 🧹 Task 1 — Data Cleaning (Pandas)

**Notebook:** `notebooks/01_data_cleaning.ipynb`

| Issue | Fix applied |
|---|---|
| Duplicate rows | `drop_duplicates()` |
| Missing OHLCV on holiday gaps | `groupby().ffill()` per ticker |
| Price outliers (Z-score > 3) | Row removal |
| NAV stored as string `"42.5,"` | `str.replace(",","")` + `pd.to_numeric()` |
| Volume as float | `.astype(int)` |

**Result:** 3,820 → 3,805 stock rows | 3,910 → 3,875 MF rows

---

## 🔍 Task 2 — Exploratory Data Analysis

**Notebook:** `notebooks/02_eda.ipynb`

| Chart | Key Insight |
|---|---|
| Cumulative Returns | ICICIBANK led with +35.8%; TCS lagged at -27.1% |
| Monthly Heatmap | Q4 months show consistent positive drift |
| Rolling Volatility | ICICIBANK spikes align with RBI rate decision periods |
| Correlation Matrix | HDFCBANK–ICICIBANK correlation 0.78 — high banking sector overlap |
| Return Distributions | All stocks show kurtosis > 3 (fat tails — leptokurtic) |
| MF NAV Growth | SBI Small Cap delivered 139% vs Axis Bluechip's 5.9% |
| Risk vs Return Scatter | ICICIBANK has best Sharpe (0.50); TCS is worst risk-adjusted |

---

## 🗄 Task 3 — SQL Analysis (SQLite / PostgreSQL)

**Notebook:** `notebooks/03_sql_analysis.ipynb`

| Query | Business Question |
|---|---|
| Q1 — Monthly avg close | Month-over-month trend per stock |
| Q2 — Top 10 daily gains | Best single-day return events |
| Q3 — High-volume sell-offs | Volume > 1.5× average on down days (institutional exits) |
| Q4 — Annual returns | Year-by-year performance breakdown |
| Q5 — MF category returns | Small Cap crushed Large Cap over 3 years |
| Q6 — Sharpe Ratio ranking | Risk-adjusted performance via window functions |

**To use PostgreSQL instead of SQLite**, change this line in `notebooks/03_sql_analysis.ipynb`:
```python
# SQLite (default, no install needed)
engine = create_engine("sqlite:///../data/processed/stockdb.sqlite")

# PostgreSQL (production)
engine = create_engine("postgresql://user:password@localhost/stockdb")
```

---

## 🌐 Task 4 — Flask API

**File:** `app/app.py`

| Endpoint | Response |
|---|---|
| `GET /` | Serves the HTML dashboard |
| `GET /api/summary` | Sharpe, volatility, total return per ticker |
| `GET /api/cumulative-returns` | Indexed return series for all tickers |
| `GET /api/returns/<ticker>` | Daily return (%) for a single ticker |
| `GET /api/volatility` | Rolling 30-day annualised volatility |
| `GET /api/correlation` | Pairwise correlation matrix |
| `GET /api/mf-nav` | Full NAV history for all mutual funds |
| `GET /api/mf-summary` | Total return and category per fund |

---

## 📺 Task 5 — Dashboard

**File:** `app/templates/dashboard.html`

Built with Plotly.js (no framework). Five pages:

- **Overview** — metric cards, cumulative returns, volatility, correlation heatmap
- **Stocks** — daily returns, return distribution, risk-return scatter
- **Mutual Funds** — NAV growth, category returns, summary table
- **Risk Analysis** — Sharpe ratio bar chart, volatility ranking, full risk metrics table
- **SQL Insights** — annual returns, MF category returns, Sharpe ranking from SQL

---

## 💡 Key Findings

1. **ICICIBANK** had the best risk-adjusted return (Sharpe: 0.50) despite not having the highest absolute return.
2. **SBI Small Cap** mutual fund returned +139% vs +5.9% for Axis Bluechip — small cap significantly outperformed large cap over this 3-year window.
3. **Banking sector concentration risk:** HDFCBANK and ICICIBANK correlation of 0.78 means holding both offers far less diversification than assumed.
4. All 5 stocks exhibit **leptokurtic return distributions** (kurtosis > 3) — fat tails mean Value at Risk models assuming normality will underestimate extreme losses.
5. **High-volume sell-off days** were concentrated in Q1 2022 (global rate hike cycle onset) and Q3 2023 (INR depreciation pressure).

---

## 🏦 Fintech Domain Context

> This project is built in the context of Indian financial markets. Key regulators:
> - **SEBI** — regulates equity markets, mutual funds, brokers
> - **AMFI** — mutual fund industry body, publishes daily NAV data
> - **RBI** — monetary policy, repo rate decisions (directly impact equity volatility)
>
> Zerodha Varsity Modules 1 & 11 provide essential background for interpreting these results.

---

## 🔧 Tech Stack

| Layer | Tool |
|---|---|
| Language | Python 3.11 |
| Data processing | Pandas, NumPy, SciPy |
| Visualisation | Matplotlib, Seaborn, Plotly.js |
| Database | SQLite (local) / PostgreSQL (production) |
| ORM | SQLAlchemy |
| API | Flask |
| Notebooks | Jupyter |
| Version control | Git / GitHub |
