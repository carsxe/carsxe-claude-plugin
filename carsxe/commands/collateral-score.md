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

3. Make an HTTP **POST** request:
   - **URL:** `https://api.carsxe.com/v1/vehicle/collateral-score?key=<CARSXE_API_KEY>&source=claude_plugin`
   - **Headers:** `Content-Type: application/json`
   - **Body (JSON):** include `loan_term_months` only if it was provided. `zip` is a string.
     ```json
     {
       "vin": "<VIN>",
       "mileage": 42000,
       "zip": "<ZIP>",
       "loan_term_months": 48
     }
     ```
     Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`.

4. Present the results clearly:
   - `lending_recommendation`: risk tier (A lowest risk to D highest), suggested maximum LTV, whether manual review is recommended, and the rationale
   - `current_values`: retail, wholesale, trade-in, and MSRP
   - `depreciation_forecast` at 12, 24, 36, and 48 months, and at loan maturity if present
   - `risk_flags`: title brands, odometer anomaly, total loss, and open high-severity recalls. Highlight any that are raised.
   - `data_gaps`: what the score could not see

   A null flag means that its source was not available, not that the vehicle is clean.

5. Handle errors gracefully:
   - 404 → no market value exists for the VIN, or Collateral Score is not enabled for the account. Show the message.
   - 502 or 504 → retry only if the body has `retryable: true`, after the `Retry-After` time.
   - Auth error → remind the user to set the `CARSXE_API_KEY` environment variable.

## Notes

- Billed as Collateral Score usage. Available on request; contact CarsXE sales to enable it.
- The example VIN `3TMKB5FNXRM012539` is free.
- For many vehicles use `/carsxe:collateral-score-batch`.
