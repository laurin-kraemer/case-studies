# Case Studies

A collection of data analytics and business intelligence case studies covering marketing optimization, financial analysis, and cryptocurrency analytics.

## Projects

### 1. Air France - SEM Campaign Analysis
**Directory:** `Air France/`

Analysis of Search Engine Marketing (SEM) campaigns to optimize marketing budget allocation and reduce costs.

**Key Objectives:**
- Minimize cost per click (CPC)
- Maximize return on advertising (ROA)
- Optimize single-click conversion rates
- Compare performance across search engines and keywords (branded vs. unbranded)

**Technologies:** R, RMarkdown

[View Project Details](Air%20France/Readme.md)

---

### 2. Cryptonaut - Cryptocurrency Dashboard
**Directory:** `Cryptonaut/`

A cryptocurrency analytics dashboard with backtesting capabilities and data from multiple APIs.

**Features:**
- Real-time cryptocurrency data from multiple sources (Santiment, CoinGecko, Glassnode, Sanbase)
- Backtesting framework using Cerebro
- Custom trading strategies
- Interactive visualizations

**Technologies:** Python, Dash/Streamlit, APIs (Santiment, CoinGecko, Glassnode)

**Key Files:**
- `app.py` - Main dashboard application
- `cerebro.py` - Backtesting engine
- `strategies.py` - Trading strategies
- `APIs/` - Data collection scripts

[View Project Details](Cryptonaut/README.md)

---

### 3. Marketing Campaign Analysis
**Directory:** `Marketing Campaign/`

Customer segmentation and marketing optimization analysis to increase purchases and improve marketing efficiency.

**Objectives:**
- Analyze customer demographics and spending patterns
- Identify key variables impacting purchasing behavior
- Develop regression models for marketing spend optimization
- Create interactive dashboards for CMO decision-making

**Technologies:** R, RMarkdown, Shiny

**Key Files:**
- `Documentation_Marketing_Campaign.Rmd` - Full analysis documentation
- `Shiny_Campaign/` - Interactive dashboard application

---

### 4. Portfolio Screener - S&P 500 Customization Tool
**Directory:** `Portfolio-Screener/`

An advanced portfolio screening tool that filters the S&P 500 to create personalized investment portfolios based on investor preferences and risk tolerance.

**Features:**
- Comprehensive data collection for all S&P 500 companies
  - Price data and technical indicators (RSI, MACD)
  - Financial metrics (Forward P/E, profit margins, beta)
  - ESG scores (Environmental, Social, Governance)
  - Analyst ratings
- Risk-based portfolio optimization using Efficient Frontier
- Customizable filtering based on investor preferences

**Technologies:** Python, pandas, yfinance

**Pipeline Steps:**
1. `Step 1` - Collect sustainability data from S&P 500
2. `Step 2` - Calculate returns, standard deviation, and mean
3. `Step 3` - Merge and clean all data
4. `Step 4` - Calculate Sharpe ratios and expected returns
5. `Step 5` - Generate correlation and covariance matrices
6. `Step 6` - Filter data based on investor criteria
7. `Step 7` - Portfolio optimization and integration

[View Project Details](Portfolio-Screener/README.md)

---

## Repository Structure

```
case-studies/
├── Air France/              # SEM campaign optimization
├── Cryptonaut/             # Cryptocurrency analytics dashboard
├── Marketing Campaign/     # Customer segmentation analysis
└── Portfolio-Screener/     # S&P 500 portfolio tool
```

## Technologies Used

- **Languages:** Python, R
- **Data Analysis:** pandas, dplyr, ggplot2
- **Visualization:** Plotly, Shiny
- **Machine Learning:** Statistical regression, portfolio optimization
- **APIs:** CoinGecko, Santiment, Glassnode, yfinance

## Getting Started

Each project directory contains its own documentation and setup instructions. Navigate to the specific project directory and refer to its README for detailed information.

## About

These case studies demonstrate practical applications of data analytics, business intelligence, and financial modeling across various domains including digital marketing, cryptocurrency trading, customer analytics, and portfolio management.
