---
name: collateral-score
description: Assess a vehicle as loan collateral (risk tier, suggested maximum LTV, values, depreciation forecast, title and recall flags) using the CarsXE Collateral Score API. Use this when a lender or the user asks about collateral risk, loan-to-value, or whether a vehicle is safe to lend against.
---

When the user wants to assess a vehicle as collateral for a loan:

1. Make sure you have the VIN, the current mileage, and a 5-digit US ZIP code. Ask for them if they are missing; do not guess. `loan_term_months` is optional (1 to 96).
2. Call the CarsXE `get_collateral_score` tool with `vin`, `mileage`, `zip` (a string), and optional `loan_term_months`.
3. Present the risk tier (A lowest risk to D highest), suggested maximum LTV, rationale, current values, and depreciation forecast.
4. Highlight raised `risk_flags`. A null flag means that its source was not available, not that the vehicle is clean. List `data_gaps`.
5. For many vehicles (a loan book or portfolio) use the collateral-score-batch skill.
6. Billed as Collateral Score usage and available on request. A not-found message can mean that it is not enabled for the account.
7. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
