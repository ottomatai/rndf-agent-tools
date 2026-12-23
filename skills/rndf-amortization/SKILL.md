---
name: rndf-amortization
description: Build a yearly amortization table or find the whole-year terms that fit an example monthly cap for a fixed-rate loan in ILS. Use for principal versus interest breakdowns or term comparisons.
---

# Read a fixed-rate amortization schedule

Use the public RNDF Streamable HTTP endpoint https://www.rndf.co.il/mcp. No credentials are needed. Work only with illustrative loan amounts. Never request income, account identifiers, a bank document or contact details.

## Year-by-year breakdown

- Ask for principal in ILS (1 to 50,000,000), nominal annual rate in percent (0 to 100) and whole years (1 to 30). Do not supply an invented rate.
- Call `calculate_amortization_schedule` with those values as `principal`, `annualRate` and `years`.
- Start with the payment and interest totals in `estimate`. Read each row from `years` as year, principal paid, interest paid and closing balance. Show a short excerpt for long terms unless the user requests the entire table. Totals can differ by a few agorot when independently rounded.
- For 120,000 ILS at zero interest over ten years the first year retires 12,000 ILS. The balance at the end of year ten is zero.

## Term comparison

Call `find_repayment_terms` with principal, annualRate and monthlyLimit (a hypothetical ILS cap between 1 and 50,000,000). Each result includes months and monthlyPayment. Compare the shortest matching term with longer terms using totalInterest. If there are no results, say no whole-year duration in the model met the cap. Do not interpret the result as a lending decision.

For 120,000 ILS, annualRate 0 and monthlyLimit 1,000, the shortest matching term is 120 months. If the rate is variable, the loan has multiple tracks or payments are indexed, explain the single fixed-rate model's limits. It excludes fees, insurance and linkage. Refer individual advice to [RNDF](https://www.rndf.co.il/contact). Never submit a form.
