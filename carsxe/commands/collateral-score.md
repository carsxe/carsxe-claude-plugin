---
description: Assess a vehicle as loan collateral
argument-hint: "<VIN> <MILEAGE> <ZIP> [LOAN_TERM_MONTHS]"
---

# CarsXE — Collateral Score

Assess a vehicle as loan collateral using the CarsXE Collateral Score API.

## Steps

1. Parse $ARGUMENTS to extract:
   - `vin` (required): 17-character VIN
   - `mileage` (required): current odometer reading in miles
   - `zip` (required): 5-digit US ZIP code. Keep leading zeros.
   - `loan_term_months` (optional): loan term, 1 to 96. Adds a value forecast at loan maturity.

   Example: `/carsxe:collateral-score 3TMKB5FNXRM012539 42000 20878 48`

2. If `vin`, `mileage`, or `zip` are missing, ask: "Please provide a VIN, mileage, and ZIP code (e.g., `/carsxe:collateral-score 3TMKB5FNXRM012539 42000 20878`)."

3. Call the CarsXE `get_collateral_score` tool with `vin`, `mileage`, `zip` (a string), and optional `loan_term_months`.

4. Present the results clearly:
   - `lending_recommendation`: risk tier (A lowest risk to D highest), suggested maximum LTV, whether manual review is recommended, and the rationale
   - `current_values`: retail, wholesale, trade-in, and MSRP
   - `depreciation_forecast` at 12, 24, 36, and 48 months, and at loan maturity if present
   - `risk_flags`: title brands, odometer anomaly, total loss, and open high-severity recalls. Highlight any that are raised.
   - `data_gaps`: what the score could not see

   A null flag means that its source was not available, not that the vehicle is clean.

5. Handle errors gracefully:
   - Not found → no market value exists for the VIN, or Collateral Score is not enabled for the account. Show the message.
   - Temporary failure → retry only if the tool says that the same request may succeed later.
   - Auth error → tell the user to run `/plugin configure carsxe@carsxe`. Never ask for the key in chat.

## Notes

- Billed as Collateral Score usage. Available on request; contact CarsXE sales to enable it.
- The example VIN `3TMKB5FNXRM012539` is free.
- For many vehicles use `/carsxe:collateral-score-batch`.
