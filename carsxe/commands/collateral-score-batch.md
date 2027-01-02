---
description: Score up to 500 vehicles as loan collateral in one batch
argument-hint: "submit|status ..."
---

# CarsXE — Collateral Score Batch

Score up to 500 vehicles as loan collateral in one batch using the CarsXE Collateral Score Batch API.

## Steps

1. Parse $ARGUMENTS to extract the action as the first token:
   - `submit` — start a batch
   - `status` — check progress and get the results

   Examples:
   - `/carsxe:collateral-score-batch submit 3TMKB5FNXRM012539,42000,20878,48 4T1BF1FK6HU280187,60000,02139`
   - `/carsxe:collateral-score-batch submit loans.csv webhookUrl=https://example.com/hook`
   - `/carsxe:collateral-score-batch status 8k2Yw1QeR4tTnVb7XcZa`

2. If no action is provided, ask: "Please provide an action: `submit` or `status` (e.g., `/carsxe:collateral-score-batch submit 3TMKB5FNXRM012539,42000,20878`)."

3. **submit**
   - Parse remaining arguments as:
     - one or more vehicles as `vin,mileage,zip[,loan_term_months]`, or a local file that has these columns
     - optional `webhookUrl=<HTTPS URL>`, called when the batch completes
   - Send 1 to 500 vehicles. Each needs `vin`, `mileage`, and `zip`. Keep leading zeros in `zip`.
   - Tell the user how many vehicles will be scored before you submit more than one.
   - Call the CarsXE `submit_collateral_score_batch` tool with `vehicles` (each with `vin`, `mileage`, `zip`, and optional `loan_term_months`) and optional `webhook_url`.
   - Present `batch_id`, `status`, and `total`. Tell the user to check it with `/carsxe:collateral-score-batch status <batch_id>`.
   - If the request times out, do not submit again without asking the user. The batch may already be running and billed.

4. **status**
   - Parse `batch_id` (required).
   - Call the CarsXE `get_collateral_score_batch` tool with `batch_id`.
   - Present the status (`processing` | `completed`), progress (`processed` / `total`), `succeeded`, and `failed`.
   - Once `completed`, present `results` in order: VIN, risk tier, suggested maximum LTV, retail value, and raised flags. For each failed vehicle show its VIN and `message`, and say if it is `retryable`.

5. Handle errors gracefully. Show the message from the tool:
   - Invalid vehicle → the message names the first invalid vehicle by index, starting at 0
   - Another batch running → another batch is still processing. Only one batch runs per account at a time.
   - Quota error → the remaining quota is smaller than the number of vehicles
   - Not found → the batch does not exist, or Collateral Score is not enabled for the account

## Notes

- Billed as Collateral Score usage per vehicle. Hard-capped and prepaid plans are charged for every vehicle at submit.
- Available on request; contact CarsXE sales to enable it.
- For a single vehicle use `/carsxe:collateral-score`.
