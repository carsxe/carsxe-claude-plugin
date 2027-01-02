---
description: Decode an international (non-US) VIN
argument-hint: "<VIN>"
---

# CarsXE — International VIN Decoder

Decode an international VIN provided in $ARGUMENTS using the CarsXE International VIN Decoder API.

## Steps

1. Parse $ARGUMENTS to extract the VIN (required).
2. If no VIN is provided, ask: "Please provide an international VIN to decode (e.g., `/carsxe:intvin WF0MXXGBWM8R43240`)."
3. Call the CarsXE `decode_international_vin` tool with `vin`.
4. Present the decoded information:
   - Country of manufacture
   - Make, Model, Year
   - Engine & transmission details
   - Body style
   - Any other returned attributes
5. Note: this endpoint is optimized for non-US VINs (European, Asian manufacturers, etc.).
6. Handle errors gracefully.
