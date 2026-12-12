# Loan EMI Calculator

A small, responsive React application that estimates a loan's monthly EMI, total interest, and total repayment.

## Run locally

Requires Node.js 18 or later.

## EMI formula

EMI = P × r × (1 + r)ⁿ / ((1 + r)ⁿ − 1)

Where:

P = loan amount
r = annual rate ÷ 12 ÷ 100 (monthly rate)
n = tenure in years × 12 (number of months)

Special case: if the rate is 0%, then EMI = P / n.

Then:

Total payment = EMI × n
Total interest = Total payment − P

#To run this project

```bash
npm install
npm run dev
```

Open the local URL (usually `http://localhost:5173`).

