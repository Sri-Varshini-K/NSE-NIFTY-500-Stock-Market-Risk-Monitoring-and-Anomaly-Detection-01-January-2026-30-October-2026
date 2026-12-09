# NSE NIFTY 500 – Stock Market Risk Monitoring and Anomaly Detection

### Python | Data Analytics | Power BI | Financial Market Analytics

##  Project Overview

This project focuses on analysing **NSE NIFTY 500 stock market data** from **01 January 2026 to 30 October 2026** using Python and Microsoft Power BI.

The objective is to analyse stock market performance, evaluate historical risk, identify unusual price and trading-volume movements, and monitor industry-wise market trends.

Python is used for data preprocessing, exploratory data analysis, feature engineering, risk assessment, and anomaly detection. The processed analytical data is then integrated into Power BI to develop interactive dashboards for stock market monitoring.

##  Project Objectives

- Analyse NSE NIFTY 500 historical stock market data.
- Perform data cleaning and preprocessing.
- Calculate daily stock returns and moving averages.
- Analyse stock performance and industry-wise returns.
- Calculate annualized volatility and maximum drawdown.
- Develop a relative stock risk scoring model.
- Classify companies into Low, Medium, and High Risk categories.
- Detect unusual stock price and trading-volume movements.
- Develop interactive Power BI dashboards for market monitoring.

##  Dataset Information

| Attribute | Details |
|---|---|
| Dataset | NSE NIFTY 500 Stock Market Data |
| Data Source | National Stock Exchange of India (NSE) |
| Analysis Period | 01 Jan 2026 – 30 Oct 2026 |
| Total Records | 100,517 |
| Companies | 497 |
| Industries | 20 |
| Trading Dates | 205 |
| Original Columns | 12 |

**Dataset Source:** [National Stock Exchange of India](https://www.nseindia.com/)

The dataset contains stock trading information such as opening price, highest price, lowest price, closing price, previous closing price, trading volume, turnover, number of trades, company name, and industry.

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Google Colab | Python notebook execution |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Excel | Dataset storage and processing |
| Power BI Desktop | Interactive dashboards |

## Project Workflow

### 1. Data Loading and Exploration
- Imported the NSE NIFTY 500 Excel dataset.
- Explored dataset structure and data types.
- Examined descriptive statistics.
- Identified unique companies, industries, and trading dates.

### 2. Data Cleaning and Validation

Performed the following validation checks:

- Missing values
- Duplicate records
- Invalid closing prices
- Negative trading volume
- Invalid high-low price records
- Date coverage

**Data Quality Results:**
- Missing values: 0
- Duplicate records: 0
- Invalid closing prices: 0
- Negative trading volume: 0

### 3. Feature Engineering

Created additional analytical features:

| Feature | Description |
|---|---|
| Month_Name | Extracted month from trading date |
| Intraday_Range | High − Low |
| Daily_Return_Pct | Daily percentage stock return |
| SMA_20 | 20-observation Simple Moving Average |
| Volatility_20D | 20-day rolling return standard deviation |
| RSI_14 | 14-period Relative Strength Index |
| Avg_Volume_20D | Previous 20-day average trading volume |
| Volume_Ratio | Current volume compared with previous average |

### 4. Stock Performance Analysis

Analysed:
- Top 10 stock gainers and losers.
- Stock-wise period returns.
- Industry-wise average returns.
- Industry-wise trading volume and turnover.
- Most traded stocks.
- Daily market turnover.
- Monthly and cumulative market performance.

### 5. Historical Risk Analysis

Evaluated stock risk using:

**Annualized Volatility**

Measures the variability of daily stock returns.

**Maximum Drawdown**

Measures the largest percentage decline from a running closing-price peak.

**Risk Score Formula**

Risk Score = (0.50 × Volatility Score) + (0.50 × Drawdown Score)

Risk classification:

| Risk Category | Risk Score |
|---|---|
| Low Risk | Below 50 |
| Medium Risk | 50 to below 80 |
| High Risk | 80 or above |

The risk model uses percentile-based scores to compare historical risk across companies.

### 6. Anomaly Detection

Implemented rule-based statistical methods to identify unusual trading activity.

**Price Anomaly**
- Identified when the absolute daily return Z-score is greater than or equal to 3 compared with the previous 20 observations.

**Volume Anomaly**
- Identified when current trading volume is at least 3 times the average volume of the previous 20 observations.

**Price and Volume Anomaly**
- Identified when both price and volume conditions are satisfied.

These anomaly flags are used for further investigation and do not automatically indicate market manipulation.

##  Power BI Dashboard

Developed three interactive dashboard pages using Microsoft Power BI.

### 1. Stock Market Overview
- Total market records
- Total companies
- Total industries
- Average risk score
- High-risk companies
- Average volatility
- Industry representation
- Daily market returns
- Industry-wise trading volume
- Monthly market activity

### 2. Stock Performance Analysis
- Top 10 performing stocks
- Industry-wise period returns
- Closing price vs 20-day SMA
- RSI 14 trend
- Stock closing-price trend
- Stock and month filters

### 3. Risk Monitoring and Anomaly Detection
- Stock distribution by risk category
- Bottom 10 stocks by period return
- Average risk score
- Total anomalies
- Anomaly rate
- Price anomalies
- Volume anomalies
- Price and volume anomalies

##  Key Findings

| Analysis | Key Finding |
|---|---|
| Dataset Coverage | 100,517 records across 497 companies |
| Industry Coverage | 20 industries |
| Data Quality | 0 missing values and 0 duplicates |
| Total Anomalies | 4,495 records |
| Anomaly Rate | 4.47% |
| Volume Anomalies | 2,620 |
| Price Anomalies | 932 |
| Price & Volume Anomalies | 943 |
| Highest Industry Representation | Financial Services – 19,891 observations |
| Best Performing Industry | Telecommunication – 34.23% |
| Lowest Performing Industry | Construction – -21.94% |
| Top Performing Stock | STLTECH – 295.27% |
| Lowest Performing Stock | ANGELONE – -88.05% |

### Risk Distribution

| Risk Category | Companies |
|---|---:|
| Low Risk | 253 |
| Medium Risk | 185 |
| High Risk | 59 |
| **Total** | **497** |

##  Project Files

The project repository contains:

- `NSE_NIFTY_500_Stock_Market_Risk_Monitoring_and_Anomaly_Detection.ipynb` – Python analysis notebook.
- `Final project - NSE NIFTY 500 STOCK.pbix` – Interactive Power BI dashboard.
- `NSE NIFTY 500 Stock Market Risk Monitoring and Anomaly Detection - Project Document.pdf` – Detailed project documentation.


##  Project Outcome

This project demonstrates how Python and Power BI can be integrated to analyse large-scale financial market datasets.

It transforms raw stock market records into meaningful analytical insights through performance evaluation, historical risk assessment, anomaly detection, and interactive visualizations.

The dashboards provide a structured way to monitor stock market behaviour, compare company performance, and identify unusual trading patterns.

##  Limitations

- The available dataset covers 497 companies rather than all 500 constituents.
- Period returns do not include dividends or corporate-action adjustments.
- The daily average return series is an equal-weighted analytical calculation, not the official NIFTY 500 index return.
- The risk score is a relative historical measure, not a forecast or probability of loss.
- Anomaly detection uses rule-based thresholds and requires further investigation.
- RSI uses a simple rolling-average implementation rather than Wilder's smoothed RSI.
