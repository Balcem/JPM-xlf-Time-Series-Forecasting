<div align="center">

# 📈 JPM vs XLF: Time Series Forecasting

### *Does a giant bank walk in step with its sector? A multivariate time series study.*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-VAR%20%7C%20VECM-4B8BBE)
![arch](https://img.shields.io/badge/arch-GARCH-8A2BE2)
![Data](https://img.shields.io/badge/Data-Yahoo%20Finance-6001D2?logo=yahoo&logoColor=white)
![Status](https://img.shields.io/badge/Status-Academic%20Project-2ea44f)

**Modeling · Forecasting · Diagnostics of a multidimensional financial time series**

</div>

---

## 🧭 Table of Contents

1. [Project Overview](#-project-overview)
2. [Learning Objectives](#-learning-objectives)
3. [Architecture & Pipeline](#-architecture--pipeline)
4. [Data](#-data)
5. [Methodology (Course-Style Walkthrough)](#-methodology-course-style-walkthrough)
6. [Project Structure](#-project-structure)
7. [Getting Started](#-getting-started)
8. [Key Results](#-key-results)
9. [Design Decisions](#-design-decisions)
10. [Resources & References](#-resources--references)
11. [Author](#-author)

---

## 🎯 Project Overview

> **Modeling question:** do **JPMorgan Chase (JPM)** and its sector index **XLF** share a **long-run equilibrium relationship**, and which model best forecasts their short-term evolution (**h = 5 to 10 trading days**)?

A major bank and the ETF of its own sector are tightly linked economically. That makes this pair ideal for:

| Technique | Why it fits this pair |
|---|---|
| 🔗 **Cointegration / VECM** | Two non-stationary prices may share a stable long-run link |
| 🔄 **VAR & Granger causality** | Does one series help predict the other? |
| 🌊 **GARCH** | Financial returns show volatility clustering |
| 🔮 **Forecast comparison** | Which model predicts best out-of-sample? |

---

## 🎓 Learning Objectives

By going through this project, you will learn how to:

- ✅ Build a **reproducible** time series workflow (config file, fixed seed, local data snapshot)
- ✅ Transform prices into **log prices, log returns and volatility** indicators
- ✅ Split data **chronologically** and avoid look-ahead bias
- ✅ Test **stationarity** (ADF, KPSS, Zivot-Andrews) and detect structural breaks
- ✅ Fit and diagnose **ARIMA, VAR, VECM and GARCH** models
- ✅ Evaluate forecasts honestly on a held-out test set

---

## 🏗️ Architecture & Pipeline

```mermaid
flowchart LR
    A[("☁️ Yahoo Finance<br/>JPM + XLF")] --> B["📥 Download once<br/>data/raw.csv"]
    B --> C["🧹 Cleaning<br/>common trading days"]
    C --> D["🧮 Indicators<br/>log price · log return<br/>MA20 · realized vol"]
    D --> E["✂️ Chronological split<br/>90% train / 10% test"]
    E --> F["🔍 Exploratory analysis<br/>& stationarity tests"]
    F --> G["🧠 Modeling<br/>ARIMA · VAR · VECM · GARCH"]
    G --> H["📊 Forecast evaluation<br/>on test set"]
    H --> I["📝 Conclusions"]

    CFG{{"⚙️ config.yaml<br/>tickers · dates · split · seed"}} -.-> B
    CFG -.-> D
    CFG -.-> E
```

### 🧩 Modeling decision tree

```mermaid
flowchart TD
    P["Log prices"] --> U{"Unit root?<br/>ADF / KPSS"}
    U -- "Yes (I(1))" --> CI{"Cointegrated?<br/>Johansen test"}
    U -- "No (I(0))" --> VAR0["VAR on levels"]
    CI -- "Yes" --> VECM["VECM<br/>short + long-run dynamics"]
    CI -- "No" --> VARR["VAR on log returns"]
    VARR --> GR["Granger causality"]
    VECM --> FC["Forecast h = 5 to 10 days"]
    VARR --> FC
    VAR0 --> FC
    R["Log returns"] --> GARCH["GARCH<br/>conditional volatility"]
```

---

## 📦 Data

| Item | Detail |
|---|---|
| 🌐 **Source** | [Yahoo Finance](https://finance.yahoo.com/) via [`yfinance`](https://github.com/ranaroussi/yfinance) |
| 🏦 **Assets** | **JPM** (JPMorgan Chase & Co.) and **XLF** (Financial Select Sector SPDR Fund) |
| 📅 **Period** | 2018-01-02 → 2025-12-31, daily (trading days) |
| 🔢 **Variable used** | **Adjusted Close** (adjusted for dividends and splits) |
| 🧮 **Derived indicators** | Log price, log return, 20-day moving average, 20-day annualized realized volatility |
| ✂️ **Split** | 90% train / 10% test, **chronological** |

### 🧮 Derived indicators

| Indicator | Formula | Used for |
|---|---|---|
| Log price | $\ln P_t$ | Unit-root tests, cointegration, VECM |
| Log return | $r_t = \ln P_t - \ln P_{t-1}$ | ARIMA, VAR, GARCH |
| 20-day moving average | $\frac{1}{20}\sum_{i=0}^{19} P_{t-i}$ | Trend visualization |
| Realized volatility | $\sigma_t = \sqrt{252}\cdot \text{sd}(r_{t-19..t})$ | Benchmark for GARCH |

---

## 📚 Methodology (Course-Style Walkthrough)

### 🔹 Step 0: Environment setup
All imports sit at the top, parameters come from `config.yaml` (shared with the R code), and a **fixed seed** makes every run identical.

### 🔹 Step 1: Data import and preparation
Data is downloaded **once** and saved to `data/raw.csv`. Later runs reload this snapshot, so the notebook works offline and survives Yahoo revising its history. Only sessions **common to both assets** are kept, as a bivariate model requires.

> 💡 **Why trading days and not a calendar business-day frequency?** Forcing a `'B'` frequency creates artificial missing values on US holidays. One time step = one trading session, the standard convention in financial econometrics.

### 🔹 Step 1.4: Chronological split
> ⚠️ **Never shuffle a time series.** A random split leaks the future into training and gives unrealistically good scores. The same cut-off date is applied to prices and returns, so every model is evaluated on the same test dates.

### 🔹 Step 2: Exploratory analysis
Plots use the full sample, but **all formal tests use the training set only**, which avoids look-ahead bias. Charts are annotated with known market events:

| 📅 Date | Event |
|---|---|
| 2020-03-16 | COVID-19 crash |
| 2022-03-16 | Fed hikes start |
| 2023-03-10 | SVB collapse |
| 2025-04-03 | US tariff shock |

### 🔹 Next steps: Modeling and evaluation
Stationarity tests, then ARIMA, VAR with Granger causality, Johansen cointegration with VECM, and GARCH, followed by an out-of-sample forecast comparison.

---

## 🗂️ Project Structure

```text
JPM-xlf-Time-Series-Forecasting/
│
├── 📓 notebook.ipynb      # Main analysis (step by step)
├── ⚙️ config.yaml         # Shared parameters (tickers, dates, split, seed)
│
├── 📁 data/
│   ├── raw.csv            # Yahoo Finance snapshot (long format)
│   └── processed.csv      # Prices, log returns, MA, volatility
│
├── 📁 figures/            # Saved plots (e.g. 01_train_test_split.png)
│
└── 📄 README.md
```

---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Balcem/JPM-xlf-Time-Series-Forecasting.git
cd JPM-xlf-Time-Series-Forecasting
```

### 2️⃣ Install dependencies
```bash
pip install numpy pandas matplotlib scipy statsmodels pyyaml yfinance arch jupyter
```

### 3️⃣ Launch the notebook
```bash
jupyter notebook notebook.ipynb
```

> 🔁 **Reproducibility:** if `data/raw.csv` exists, it is reloaded instead of downloaded. The random seed is read from `config.yaml`.

---

## 🏆 Key Results

> 📝 *Fill in this section once your final results are ready.*

| Question | Finding |
|---|---|
| Are JPM and XLF cointegrated? | _Yes / No (Johansen test, p = …)_ |
| Does XLF Granger-cause JPM (or vice versa)? | _…_ |
| Best forecasting model (lowest RMSE / MAE) | _…_ |
| Volatility clustering captured by GARCH? | _…_ |

---

## 🧠 Design Decisions

| Decision | Reason |
|---|---|
| **Adj Close** instead of Close | Removes artificial jumps on ex-dividend dates |
| **Log returns** | Additive over time and closer to normal |
| **Local data snapshot** | Reproducibility and offline use |
| **Shared `config.yaml`** | One place to change parameters, used by both Python and R |
| **Tests on training set only** | Prevents look-ahead bias |
| **Chronological 90/10 split** | A forecasting model must never see the future |

---

## 🔗 Resources & References

- 📘 [Forecasting: Principles and Practice (Hyndman & Athanasopoulos)](https://otexts.com/fpp3/)
- 📗 [statsmodels: Time Series Analysis](https://www.statsmodels.org/stable/tsa.html)
- 📙 [statsmodels: VAR](https://www.statsmodels.org/stable/vector_ar.html)
- 📕 [`arch` library (GARCH)](https://arch.readthedocs.io/)
- 📊 [yfinance documentation](https://github.com/ranaroussi/yfinance)
- 🏦 [JPM on Yahoo Finance](https://finance.yahoo.com/quote/JPM) · [XLF on Yahoo Finance](https://finance.yahoo.com/quote/XLF)

---

## 👩‍💻 Author

**Balsem Alaoua**
🎓 Data Science & AI, TEK-UP University
🔗 [GitHub](https://github.com/Balcem) · [LinkedIn](https://www.linkedin.com/in/alaoua-balsem-7662aa224/)

---

<div align="center">

⭐ *If you found this project useful, consider giving it a star!* ⭐

</div>
