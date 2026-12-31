---
name: recalls-campaigns
description: Look up manufacturer recall campaign codes (such as Volkswagen 37M2) using the CarsXE Recall Campaigns API. Use this when the user has one or more campaign or recall codes from a manufacturer or dealer and wants to know what they mean.
---

When the user has a manufacturer recall campaign code and wants to know what it is:

1. Make sure you know the make. Ask for it if it is missing.
2. **One code** — call (costs 5 credits; a code without a match returns 404 and is not billed). URL-encode the values:
   ```
   GET https://api.carsxe.com/v1/recalls-campaigns?key={CARSXE_API_KEY}&make={MAKE}&code={CODE}&source=claude_plugin
   ```
3. **2 to 100 codes for the same make** — call (costs 5 credits per matched code):
   ```
   POST https://api.carsxe.com/v1/recalls-campaigns/bulk?key={CARSXE_API_KEY}&source=claude_plugin
   Content-Type: application/json
   {"make":"...","codes":["...","..."]}
   ```
4. Present each campaign: code, recall class, description, NHTSA campaign number, component, models, and model years. For bulk, also list the `unmatched` codes.
5. To check a specific vehicle for open recalls use `/v1/recalls` with its VIN instead.
6. If the API key is missing, tell the user to set the `CARSXE_API_KEY` environment variable.
