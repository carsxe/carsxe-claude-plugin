---
name: collateral-score
description: Assess a vehicle as loan collateral (risk tier, suggested maximum LTV, values, depreciation forecast, title and recall flags) using the CarsXE Collateral Score API. Use this when a lender or the user asks about collateral risk, loan-to-value, or whether a vehicle is safe to lend against.
---

When the user wants to assess a vehicle as collateral for a loan:

1. Make sure you have the VIN, the current mileage, and a 5-digit US ZIP code. Ask for them if they are missing; do not guess. `loan_term_months` is optional (1 to 96).
2. Make an HTTP **POST** request. Include only provided fields:
   ```
   POST https://api.carsxe.com/v1/vehicle/collateral-score?key={CARSXE_API_KEY}&source=claude_plugin
   Content-Type: application/json
   {"vin":"...","mileage":42000,"zip":"20878","loan_term_months":48}
   ```
3. Present the risk tier (A lowest risk to D highest), suggested maximum LTV, rationale, current values, and depreciation forecast.
4. Highlight raised `risk_flags`. A null flag means that its source was not available, not that the vehicle is clean. List `data_gaps`.
5. For many vehicles (a loan book or portfolio) use the collateral-score-batch skill.
6. Billed as Collateral Score usage and available on request. A 404 can mean that it is not enabled for the account.
7. If the API key is missing, tell the user to set the `CARSXE_API_KEY` environment variable.
