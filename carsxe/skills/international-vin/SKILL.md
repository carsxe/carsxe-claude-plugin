---
name: international-vin
description: Decode an international (non-US) VIN using the CarsXE API. Use this when a user provides a VIN from a European, Asian, or other non-US vehicle and wants to decode it.
---

When the user provides a VIN that appears to be from a non-US vehicle (European, Asian, etc.):

1. Call the CarsXE `decode_international_vin` tool with `vin`.
2. Present the decoded data: country of manufacture, make, model, year, engine, transmission, body style.
3. Note this endpoint is optimized for international VINs outside the US market.
4. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
