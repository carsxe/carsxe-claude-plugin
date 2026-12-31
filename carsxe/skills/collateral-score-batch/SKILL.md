---
name: collateral-score-batch
description: Score up to 500 vehicles as loan collateral in one batch using the CarsXE Collateral Score Batch API. Use this when the user wants to score or re-score a loan book, portfolio, or CSV of vehicles, or asks about the status of a collateral score batch.
---

When the user wants collateral scores for many vehicles (a loan book, a portfolio, or a CSV):

1. **Submit** — POST 1 to 500 vehicles, each with `vin`, `mileage`, and `zip` (`loan_term_months` is optional). It is billed as Collateral Score usage per vehicle, so confirm the number of vehicles with the user first:
   ```
   POST https://api.carsxe.com/v1/vehicle/collateral-score/batch?key={CARSXE_API_KEY}&source=claude_plugin
   Content-Type: application/json
   {"vehicles":[{"vin":"...","mileage":42000,"zip":"20878","loan_term_months":48}],"webhook_url":"..."}
   ```
   Include only provided fields. Return `batch_id`, `status`, and `total`. If the request times out, do not submit again without asking the user.
2. **Status and results** — poll until `status` is `completed`:
   ```
   GET https://api.carsxe.com/v1/vehicle/collateral-score/batch?key={CARSXE_API_KEY}&batch_id={BATCH_ID}&source=claude_plugin
   ```
3. Present each result: VIN, risk tier, suggested maximum LTV, retail value, and raised flags. List failed vehicles with their `message`.
4. A 409 means that another batch is still processing. Only one runs per account at a time.
5. For a single vehicle use the collateral-score skill.
6. If the API key is missing, tell the user to set the `CARSXE_API_KEY` environment variable.
