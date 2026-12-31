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
   - Make an HTTP **POST** request:
     - **URL:** `https://api.carsxe.com/v1/vehicle/collateral-score/batch?key=<CARSXE_API_KEY>&source=claude_plugin`
     - **Headers:** `Content-Type: application/json`
     - **Body (JSON):** include only the fields that were provided:
       ```json
       {
         "vehicles": [
           { "vin": "<VIN>", "mileage": 42000, "zip": "<ZIP>", "loan_term_months": 48 }
         ],
         "webhook_url": "<URL>"
       }
       ```
   - Present `batch_id`, `status`, and `total`. Tell the user to check it with `/carsxe:collateral-score-batch status <batch_id>`.
   - If the request times out, do not submit again without asking the user. The batch may already be running and billed.

4. **status**
   - Parse `batch_id` (required).
   - Make an HTTP GET request:
     ```
     GET https://api.carsxe.com/v1/vehicle/collateral-score/batch?key=<CARSXE_API_KEY>&batch_id=<BATCH_ID>&source=claude_plugin
     ```
   - Present the status (`processing` | `completed`), progress (`processed` / `total`), `succeeded`, and `failed`.
   - Once `completed`, present `results` in order: VIN, risk tier, suggested maximum LTV, retail value, and raised flags. For each failed vehicle show its VIN and `message`, and say if it is `retryable`.

5. Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`. Handle errors gracefully:
   - 400 → the message names the first invalid vehicle by index, starting at 0
   - 409 → another batch is still processing. Only one batch runs per account at a time.
   - 429 → the remaining quota is smaller than the number of vehicles
   - 404 → batch not found, or Collateral Score is not enabled for the account

## Notes

- Billed as Collateral Score usage per vehicle. Hard-capped and prepaid plans are charged for every vehicle at submit.
- Available on request; contact CarsXE sales to enable it.
- For a single vehicle use `/carsxe:collateral-score`.
