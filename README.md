# Credit Portfolio Tracker

A small Excel tracker for loans that I made as a portfolio project. You put in a loan and its payments, and the Dashboard shows how much has been paid, what is late and which loans look risky.

## About this project
A learning tool for tracking a small loan portfolio: payments, late loans, how heavy a client's debt is, and the planned payment schedule.
It doesn't use real bank formulas or scoring models, so it can't approve loans or predict defaults.
All data is made up. Use it for study, not for real lending decisions.

<img src="images/dashboard.png" width="600" alt="Dashboard">

## How to use it
1. Add each loan on the Loans sheet (green cells only).
2. Add each payment you receive on the Payments sheet.
3. Open the Dashboard to see the numbers.

<a href="images/dashboard-charts.png"><img src="images/dashboard-charts.png" width="600" alt="Dashboard charts"></a>

The white and grey cells are formulas, so leave them alone.

## What's inside

| Sheet | What it does |
|---|---|
| **Dashboard** | Main numbers, a list of the most overdue loans, and charts |
| **Loans** | One row per loan. Green columns are for you, the rest is calculated |
| **Payments** | A list of payments that were actually received |
| **Schedule** | The payment plan for every loan. It is built automatically, you don't type here |
| **Settings** | The date used for the check ("as-of date") and a few limits |

## What to fill in (Loans)
Loan ID, Client ID, issue date, amount, yearly interest rate, interest type (Annuity or Flat), number of months (1–24), first payment date, monthly income, monthly expenses and other monthly debt payments.

<a href="images/loans.png"><img src="images/loans.png" width="600" alt="Loans sheet"></a>

One client can have several loans. Use the same Client ID and a new Loan ID.

## What the terms mean

| Term | In simple words |
|---|---|
| **Total to repay** | Everything the client has to pay back, loan plus interest. Calculated for you |
| **Annuity** | Equal monthly payments. Interest is charged on what is still owed |
| **Flat** | Interest is charged on the full loan amount for the whole time |
| **Monthly instalment** | Total to repay divided by the number of months |
| **DTI** | Share of monthly income that goes to debt payments (other debts + this loan) |
| **Free cash after instalment** | Income minus expenses, other debts and this loan's payment. Below zero means the budget doesn't cover it |
| **Affordability flag** | Low, Moderate or High burden based on DTI. "Negative cash" if free cash is below zero. It is a hint, not a credit score |
| **Paid to date / Outstanding** | What has been paid so far / what is still left to pay |
| **Overdue** | A payment whose date has passed and that is not fully paid |
| **Days past due** | Days since the oldest unpaid payment was due |
| **Status** | Active (nothing late), Overdue, Repaid on time, Repaid late, or Check data (something is wrong in the inputs) |
| **PAR** | Share of the money still owed that sits in loans more than 30 days late (you can change the 30 in Settings) |
| **Repayment rate** | How much of the money that was due has been paid |
| **Paid on time rates** | Share of finished loans, and of paid instalments, that were paid on time |

Payments are always counted against the oldest unpaid instalment first.

## Excel functions used
These are the main ones, not the full list.

| Function | Used for |
|---|---|
| `IF`, `IFERROR`, `AND`, `OR` | Conditions and showing blanks instead of errors |
| `SUMIFS`, `COUNTIF`, `COUNTIFS` | Adding and counting with conditions (paid per loan, loans per status) |
| `MINIFS`, `MAXIFS` | Finding the date a payment was covered and the longest delay |
| `INDEX`, `MATCH`, `LARGE` | Pulling data from other sheets and building the "most overdue" list |
| `PMT` | Monthly payment for the Annuity type |
| `EDATE` | Moving a date forward by months (building the payment plan) |
| `ROUND`, `MIN`, `MAX`, `SUM` | Rounding and basic math |
| `ISNUMBER` | Checking that an input is really a number or a date |

## Your data stays with you
The file has no macros and no connection to the internet. After you fill it in, the data stays in the file on your computer and is not sent anywhere. Just keep in mind that if you upload the filled-in file to GitHub or a cloud drive, you are sharing it yourself. Don't publish real client data.

## Limits
- Up to 200 loans, 3,000 payments and 24 months per loan. To go further, copy the last row down and extend the ranges.
- Not included: day-by-day interest, penalties, fees, grace periods, restructuring, forecasts and other currencies.

The formulas in this workbook were written with the help of AI.
