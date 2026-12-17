# Walmart Stock Analysis and Volatility Forecasting

## Overview

This project analyzes Walmart's historical stock prices using financial time series models to examine return behavior, volatility patterns, and short-term price movements. It compares ARIMA and GARCH models to evaluate their ability to capture the statistical characteristics of financial returns and generate 10-day forecasts.

The analysis explores the relationship between stock returns, market volatility, and financial risk using statistical modeling and time series techniques in R.

## Objectives

- Analyze historical stock prices and daily log returns.
- Investigate stationarity, autocorrelation, and volatility clustering.
- Examine the distributional properties of financial returns.
- Compare alternative time series models using statistical diagnostics and information criteria.
- Forecast stock prices and volatility over a 10-trading-day horizon.

## Dataset

| Attribute | Description |
|-----------|-------------|
| Company | Walmart Inc. (WMT) |
| Source | Yahoo Finance |
| Period | January 2020 to December 2025 |
| Frequency | Daily |
| Adjusted Closing Prices | 1,491 |
| Daily Log Returns | 1,490 |

Adjusted closing prices were used to account for dividends and corporate actions. Daily percentage log returns were calculated using the following transformation:

$$
r_t = 100 \times \ln\left(\frac{P_t}{P_{t-1}}\right)
$$

where $P_t$ represents the adjusted closing price on trading day $t$.

## Tools and Technologies

- **Programming Language:** R
- **Development Environment:** RStudio
- **Documentation:** R Markdown
- **Libraries:** quantmod, tseries, forecast, fGarch

## Methodology

### 1. Exploratory Data Analysis

- Visualized historical stock prices and daily log returns.
- Calculated descriptive statistics, skewness, and excess kurtosis.
- Examined autocorrelation (ACF) and partial autocorrelation (PACF) functions.
- Evaluated normality using Q-Q plots.
- Investigated patterns of volatility clustering.

### 2. Statistical Testing

The following statistical tests were conducted to evaluate the properties of the time series.

| Test | Purpose |
|------|---------|
| Augmented Dickey-Fuller (ADF) | Test for the presence of a unit root |
| KPSS | Evaluate stationarity |
| Ljung-Box | Assess serial correlation |
| Mean Return Test | Determine whether average returns differ significantly from zero |
| Skewness Test | Evaluate distributional asymmetry |
| Excess Kurtosis Test | Identify heavy-tailed return behavior |

### 3. Model Development

Two primary models were selected for comparison.

| Model | Purpose |
|-------|---------|
| ARIMA(0,1,0) with drift | Model log price movements and forecast future stock prices |
| GARCH(1,1) with Student-t innovations | Capture volatility clustering and heavy-tailed returns |

Alternative model specifications were evaluated using:

- Akaike Information Criterion (AIC)
- Bayesian Information Criterion (BIC)
- Parameter significance
- Residual diagnostics
- Distributional assumptions

### 4. Model Diagnostics

Model adequacy was evaluated through:

- Residual autocorrelation analysis
- Standardized residual analysis
- Squared standardized residual analysis
- Ljung-Box tests
- Q-Q plots

### 5. Forecasting

Both models were used to generate 10-step-ahead forecasts for Walmart's stock price. The GARCH model was also used to estimate future conditional volatility and examine how financial risk evolves over the forecast horizon.

## Key Findings

- Daily log returns exhibited stationarity, while log prices were nonstationary.
- Daily returns had a standard deviation of 1.451%.
- Excess kurtosis of 12.573 indicated substantially heavier tails than a normal distribution.
- Significant autocorrelation in squared and absolute returns provided evidence of volatility clustering.
- The Student-t GARCH(1,1) model achieved the lowest AIC and BIC among the GARCH specifications evaluated.

### Descriptive Statistics

| Metric | Value |
|--------|-------|
| Mean Daily Log Return | 0.0771% |
| Daily Standard Deviation | 1.451% |
| Maximum Daily Log Return | 11.07% |
| Minimum Daily Log Return | -12.08% |
| Skewness | -0.119 |
| Excess Kurtosis | 12.573 |

## Forecast Results

The last observed adjusted closing price was **$113.92 on December 5, 2025**.

| Metric | ARIMA | Student-t GARCH |
|--------|-------|-----------------|
| Daily Mean Log Return Forecast | 0.0771% | 0.0841% |
| 10-Day Stock Price Forecast | $114.80 | $114.88 |
| Forecast Horizon | 10 trading days | 10 trading days |
| Forecast Date | December 19, 2025 | December 19, 2025 |

The GARCH model projected a gradual decline in daily volatility from 1.419% to 1.386% over the forecast horizon.

## Conclusion

Both models produced similar short-term stock price forecasts. However, the Student-t GARCH(1,1) model provided a more comprehensive representation of financial risk by accounting for volatility clustering and heavy-tailed returns.

The analysis highlights the importance of incorporating time-varying volatility into financial modeling and investment risk assessment. Although the selected GARCH model captured much of the observed volatility behavior, it continued to underestimate some extreme losses.

## Limitations

- The analysis focuses on a single publicly traded company.
- Forecasts are based on historical price and return behavior.
- External macroeconomic factors and company-specific events are excluded from the models.
- Out-of-sample forecasting accuracy was not evaluated.
- Extreme market movements remain difficult to capture accurately.

## Project Files

| File | Description |
|------|-------------|
| [Walmart Stock Analysis.Rmd](Walmart%20Stock%20Analysis.Rmd) | R Markdown source code containing data collection, statistical analysis, model fitting, diagnostics, and forecasting. |
| [Walmart Stock Analysis.pdf](Walmart%20Stock%20Analysis.pdf) | Complete project report with visualizations, statistical results, interpretations, and conclusions. |

## How to Run

### Prerequisites

- R
- RStudio
- LaTeX distribution (for PDF generation)

### 1. Install Dependencies

```r
install.packages(c("quantmod", "tseries", "forecast", "fGarch", "rmarkdown", "knitr"))
```

### 2. Load Libraries

```r
library(quantmod)
library(tseries)
library(forecast)
library(fGarch)
```

### 3. Retrieve Historical Data

```r
getSymbols("WMT", from = "2020-01-01", to = "2025-12-07")
```

### 4. Run the Analysis

1. Clone or download this repository.
2. Open the `.Rmd` file in RStudio.
3. Run the code chunks sequentially or select **Knit to PDF** to reproduce the complete report.

Historical stock data is retrieved directly from Yahoo Finance using the `quantmod` package. No manual dataset download is required.

## Skills Demonstrated

- Financial Data Analysis
- Time Series Analysis
- Statistical Modeling
- Volatility Modeling
- Financial Risk Analysis
- Hypothesis Testing
- Model Selection and Validation
- Forecasting
- Data Visualization
- Reproducible Research
- Technical Report Writing

## Author

**Shikha Ashara**  
University of Wisconsin-Madison  
B.S. Statistics and Data Science

## Academic Context

Completed as the final project for STAT 461: Financial Statistics, Fall 2026.
