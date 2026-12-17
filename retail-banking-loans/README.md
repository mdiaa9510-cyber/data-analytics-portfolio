# Retail Banking Loan Analytics

A Tableau dashboard for a retail loan book: who the borrowers are, how much they borrow, what they borrow for, and where they are.

![Retail banking loan analytics dashboard](screenshots/dashboard.png)

[Open the dashboard on Tableau Public](https://public.tableau.com/app/profile/mohamed.diaa7252/viz/retailbanking2/RetailBankingLoanAnalytics)

## Dataset

Loan-level retail banking data: loan amount, duration, purpose, loan status, issue date, borrower sex, and the customer, city and state behind each loan.

## The dashboard

- **KPI row:** 4,500 total accounts, $151,410 average loan amount, 36.49 average duration, 682 total loans.
- **Loans by Gender:** 51.0% female (348 loans) and 49.0% male (334 loans).
- **Loan Amount by City:** New York City leads at $12.9M, then Houston, Chicago, Los Angeles, Phoenix, Portland, Atlanta, Philadelphia, Charleston and New Haven.
- **Loan Purposes:** home is 78.7% of the loans (537), then debt consolidation at 11.0% (75), home improvement at 5.9% (40) and car at 4.4% (30).
- **Paid Loans Over Time:** monthly paid loan amount from 2014 to 2018.
- **Loan Amount by State:** Connecticut leads at $17.0M.
- **Top N Customers by loans:** the largest borrowers by loan amount.
- **Filters:** two Top N parameters (Top N Cities, Top N Customers) set how many cities and customers the charts show, and check-box panels filter by state, sex and purpose.

## Workbook

`workbook/retail-banking-2.twbx` is the packaged workbook, including the data extract. Open it in Tableau Desktop or Tableau Public. The dashboard uses Tableau parameters and filter actions, so the Top N sliders and the filter panels work in the packaged file.

## Tools

- Tableau: worksheets, calculated fields, parameters, filter actions, dashboard layout

## Repository structure

```
├── screenshots/
│   └── dashboard.png
├── workbook/
│   └── retail-banking-2.twbx
└── README.md
```
