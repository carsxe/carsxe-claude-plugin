# CarsXE — Recall Campaigns

Look up manufacturer recall campaign codes (e.g. Volkswagen `37M2`) using the CarsXE Recall Campaigns API.

## Steps

1. Parse $ARGUMENTS to extract:
   - `make` (required): vehicle manufacturer (e.g. `volkswagen`)
   - `code` (required): one or more manufacturer campaign codes (e.g. `37M2`). Up to 100 codes, all for the same make.

   Examples:
   - `/carsxe:recalls-campaigns volkswagen 37M2` → single lookup
   - `/carsxe:recalls-campaigns volkswagen 24TT 37M2` → bulk lookup

2. If `make` or `code` are missing, ask: "Please provide a make and campaign code (e.g., `/carsxe:recalls-campaigns volkswagen 37M2`)."

3. **One code** — make an HTTP GET request. URL-encode the values:

   ```
   GET https://api.carsxe.com/v1/recalls-campaigns?key=<CARSXE_API_KEY>&make=<MAKE>&code=<CODE>&source=claude_plugin
   ```

   Present the campaign: code, recall class, description, NHTSA campaign number, component, models, model years, and confidence. A 404 means that no campaign matches this make and code.

4. **Several codes** — make an HTTP **POST** request:
   - **URL:** `https://api.carsxe.com/v1/recalls-campaigns/bulk?key=<CARSXE_API_KEY>&source=claude_plugin`
   - **Headers:** `Content-Type: application/json`
   - **Body (JSON):**
     ```json
     {
       "make": "<MAKE>",
       "codes": ["<CODE>", "..."]
     }
     ```

   Present the `matched` campaigns, then list the `unmatched` codes. A 404 here means that campaign lookup is not enabled for the account.

5. Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`. Handle errors gracefully (invalid make or code, insufficient credits, auth error).

## Notes

- A single lookup costs 5 credits. A bulk lookup costs 5 credits per matched code. Codes without a match and duplicates are not billed.
- An empty `nhtsa_campaign_number` means the code is known only from a service bulletin.
- This explains a campaign code. To check a vehicle for open recalls use `/carsxe:recalls`.
