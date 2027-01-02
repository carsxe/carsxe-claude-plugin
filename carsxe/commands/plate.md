---
description: Look up a vehicle from its license plate
argument-hint: "<PLATE> <COUNTRY> [STATE]"
---

# CarsXE — License Plate Decoder

Decode the license plate provided in $ARGUMENTS using the CarsXE Plate Decoder API.

## Steps

1. Parse $ARGUMENTS to extract:
   - `plate` (required): the license plate number
   - `country` (required): 2-letter country code (e.g., `US`, `GB`, `DE`)
   - `state` (optional): state or province code (e.g., `CA`, `NSW`, `ON`). Required for Australia and Canada. Improves accuracy for US plates
   - `district` (optional): district of the registration. Required for Pakistan plates from Khyber-Pakhtunkhwa

   Examples:
   - `/carsxe:plate 7XER187 US CA` → plate=7XER187, country=US, state=CA
   - `/carsxe:plate AB123CD GB` → plate=AB123CD, country=GB

2. If `plate` or `country` are missing, ask: "Please provide a plate number and country code (e.g., `/carsxe:plate 7XER187 US CA`)."

3. Call the CarsXE `decode_license_plate` tool with `plate`, `country`, and, if the user provided them, `state` and `district`.

4. Present the results clearly:
   - Vehicle Make, Model, Year
   - VIN (if returned)
   - Registration details (if available)
   - Engine & trim info

5. Handle errors gracefully (plate not found, invalid country, missing API key).
