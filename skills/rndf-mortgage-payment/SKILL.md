---
name: rndf-mortgage-payment
description: Estimate and compare equal monthly payments for fixed, unlinked ILS mortgage scenarios using RNDF. Use when the user supplies a loan principal, annual nominal interest percentage and whole years.
---

# Compare hypothetical mortgage payments

Ask for the loan principal in ILS, annual percentage rate and term in years. Use hypothetical amounts only. Never ask for identity, contact details, a bank statement, account number, income or a customer file. Do not infer an interest rate from an old article.

1. Call `estimate_mortgage_payment` on https://www.rndf.co.il/mcp using Streamable HTTP without credentials. Inputs are `principal` (1–50,000,000), `annualRate` (0–100, 5 means 5%) and `years` (integer 1–30).
2. If MCP is unavailable, POST the same JSON to https://www.rndf.co.il/estimate with Content-Type application/json, or link to [the interactive calculator](https://www.rndf.co.il/calculator).
3. Report monthly payment, total repaid, and total interest in ILS with the chosen assumptions. For comparisons, keep unchanged inputs visible. Use the returned totals, since rounding each monthly payment may produce a different total.
4. State that the calculation assumes fixed interest, equal payments, no indexation, insurance or fees. It is illustrative. Direct personalized decisions and bank approvals to a qualified advisor. Do not apply for loans, submit leads, or imply eligibility.

## Verification

For `{"principal":120000,"annualRate":0,"years":10}` expect 120 payments of 1,000 ILS and zero interest. If the term is missing or invalid, ask for a whole number between 1 and 30. On HTTP 429, respect Retry-After. Avoid repeated retries.
