# Efficient Market Hypothesis (EMH) — Empirical Validation using Indian Equity Data

## Overview
This project empirically tests the **semi-strong form of the Efficient Market Hypothesis (EMH)** using cross-sectional data of Indian-listed firms.

The study examines whether publicly available firm-level information from 2014 can predict stock returns over the period **2014–2018**.

---

## Dataset
- Sample Size: 142 firms
- Time Period: 2014 → 2018
- Country: India

### Variables Used
- **Dependent Variable**
  - Return (% change in stock price)

- **Independent Variables**
  - ROE (Return on Equity)
  - ROC (Return on Capital)
  - DKR (Debt-to-Capital Ratio)
  - EPS (Earnings Per Share)
  - Net Income
  - CEO Salary

---

## Methodology

Three OLS regression models were estimated:

1. **Model 1 (Base Model)**  
   Uses raw variables

2. **Model 2 (Log-Transformed Model)**  
   Applies log transformation to skewed variables

3. **Model 3 (Corrected Model)**  
   Removes multicollinearity (ROC excluded)

---

## Key Findings

- Joint F-test fails to reject EMH at 5% significance level
- Very low explanatory power (R² < 7.5%)
- Only **ROE is statistically significant** in corrected model
- ROE has a **negative relationship with returns**
- Suggests **value premium effect**

---

## Interpretation

- Markets are **largely efficient**
- Limited evidence of predictability
- High-ROE firms may be **overpriced**

---

## Tools & Libraries

- Python
- Pandas
- NumPy
- Statsmodels
- Matplotlib / Seaborn

---

## Project Structure
"# EMH-analysis-using-Indian-equity-data-2014-2018-" 
