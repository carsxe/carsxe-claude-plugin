---
name: recalls-campaigns
description: Look up manufacturer recall campaign codes (such as Volkswagen 37M2) using the CarsXE Recall Campaigns API. Use this when the user has one or more campaign or recall codes from a manufacturer or dealer and wants to know what they mean.
---

When the user has a manufacturer recall campaign code and wants to know what it is:

1. Make sure you know the make. Ask for it if it is missing.
2. **One code** — call the CarsXE `get_recall_campaign` tool with `make` and `code` (costs 5 credits; a code without a match is not billed).
3. **2 to 100 codes for the same make** — call the CarsXE `get_recall_campaigns_bulk` tool with `make` and `codes`, a list (costs 5 credits per matched code).
4. Present each campaign: code, recall class, description, NHTSA campaign number, component, models, and model years. For bulk, also list the `unmatched` codes.
5. To check a specific vehicle for open recalls use the vehicle-recalls skill with its VIN instead.
6. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
