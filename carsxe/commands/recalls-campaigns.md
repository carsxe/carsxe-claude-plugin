---
description: Look up manufacturer recall campaign codes
argument-hint: "<MAKE> <CODE> [CODE...]"
---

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

3. **One code** — call the CarsXE `get_recall_campaign` tool with `make` and `code`.

   Present the campaign: code, recall class, description, NHTSA campaign number, component, models, model years, and confidence. A not-found message means that no campaign matches this make and code.

4. **Several codes** — call the CarsXE `get_recall_campaigns_bulk` tool with `make` and `codes` (a list).

   Present the `matched` campaigns, then list the `unmatched` codes. Campaign lookup must be enabled for the account.

5. Handle errors gracefully (invalid make or code, insufficient credits, auth error).

## Notes

- A single lookup costs 5 credits. A bulk lookup costs 5 credits per matched code. Codes without a match and duplicates are not billed.
- An empty `nhtsa_campaign_number` means the code is known only from a service bulletin.
- This explains a campaign code. To check a vehicle for open recalls use `/carsxe:recalls`.
