# IFRS 9 Credit Risk Modelling and Expected Credit Loss Analysis

## Project Overview

This project develops a simplified end-to-end credit risk modelling pipeline for a wholesale lending portfolio of 5,000 borrowers.

The project covers the complete workflow from borrower financial data and Probability of Default modelling to IFRS 9 staging and Expected Credit Loss calculation.

## Project Objectives

The main objectives of this project are:

- Generate and analyse a wholesale borrower portfolio
- Calculate financial risk indicators such as leverage and interest coverage
- Build a Probability of Default (PD) model using Logistic Regression
- Evaluate model performance using ROC-AUC and classification metrics
- Assign borrowers to simplified IFRS 9 stages
- Estimate Loss Given Default (LGD)
- Estimate Exposure at Default (EAD)
- Calculate Expected Credit Loss (ECL)
- Analyse portfolio-level credit risk

## Project Structure

    notebooks/
    ├── 01_...
    ├── 02_...
    ├── 03_...
    ├── 04_ifrs9_staging_ecl.ipynb
    └── 05_portfolio_analysis_dashboard.ipynb

    data/
    ├── wholesale_portfolio.csv
    ├── ifrs9_portfolio_ecl.csv
    ├── final_ecl_summary.csv
    ├── top_risk_borrowers.csv
    └── final_project_insights.csv

    README.md

## Methodology

### 1. Financial Risk Indicators

The borrower portfolio includes financial variables such as revenue, EBITDA, debt and interest expense.

Two key credit risk ratios were calculated:

- Leverage = Debt / EBITDA
- Interest Coverage = EBITDA / Interest Expense

Higher leverage and lower interest coverage generally indicate higher credit risk.

### 2. Probability of Default Model

A Logistic Regression model was used to estimate the Probability of Default (PD).

The main model features were:

- Leverage
- Interest coverage

The model produced borrower-level predicted probabilities of default.

### 3. Model Performance

The PD model achieved a ROC-AUC score of approximately 0.645.

The model was also evaluated using classification metrics and different probability thresholds.

### 4. Simplified IFRS 9 Staging

Borrowers were assigned to stages based on their predicted PD:

- Stage 1: PD below 3%
- Stage 2: PD between 3% and 8%
- Stage 3: PD equal to or above 8%

### 5. LGD and EAD Assumptions

Loss Given Default assumptions were assigned by stage:

- Stage 1: LGD of 30%
- Stage 2: LGD of 40%
- Stage 3: LGD of 60%

Exposure at Default (EAD) was approximated using borrower debt.

### 6. Expected Credit Loss Calculation

Expected Credit Loss was calculated using:

ECL = PD × LGD × EAD

## Final Portfolio Results

- Total Borrowers: 5,000
- Total EAD: ₹1,039,075.78 crore
- Total ECL: ₹36,151.92 crore
- Average Predicted PD: 5.92%
- Highest ECL Industry: Manufacturing
- Manufacturing ECL: ₹8,727.72 crore
- Stage with Highest ECL: Stage 3

## Key Insights

- Stage 2 contained the largest number of borrowers.
- Stage 3 generated the largest share of Expected Credit Loss.
- Stage 3 borrowers had the highest average PD and average ECL.
- Manufacturing generated the highest total ECL among the industries in the portfolio.
- The highest-risk borrowers were concentrated in Stage 3.

## Tools and Libraries

The project was developed using Python and the following libraries:

- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Disclaimer

This project is for educational and portfolio purposes. The borrower data, default outcomes, and IFRS 9 assumptions are simplified and synthetic. A real-world credit risk model would require historical data, calibration, validation, regulatory considerations, and more sophisticated PD, LGD, and EAD methodologies.