---
name: lien-theft
description: Check for active liens and theft records on a vehicle by VIN using the CarsXE API. Use this when a user asks whether a car has a lien or is stolen, or wants to check this before buying.
---

When the user asks about liens or theft status on a vehicle:

1. Call the CarsXE `check_lien_and_theft` tool with `vin`.
2. Present the lien status and theft records clearly.
3. Highlight any active liens or theft flags prominently — these are critical red flags for buyers.
4. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
