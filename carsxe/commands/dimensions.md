---
description: Get vehicle measurements, parking category, and weight class
argument-hint: "<VIN> | <PLATE> <STATE> | <YEAR> <MAKE> <MODEL> <TRIM>"
---

# CarsXE — Vehicle Dimensions

Get a vehicle's measurements, parking category, and weight class using the CarsXE Vehicle Dimensions API.

## Steps

1. Parse $ARGUMENTS to extract exactly one of these sets:
   - `vin`: 17-character VIN
   - `plate` and `state`: US license plate and 2-letter state code
   - `year`, `make`, `model`, and `trim`: all four are required

   Examples:
   - `/carsxe:dimensions 3TMKB5FNXRM012539` → vin
   - `/carsxe:dimensions 7XER187 CA` → plate=7XER187, state=CA
   - `/carsxe:dimensions 2024 Toyota Tacoma SR5` → year, make, model, trim

2. If no complete set is provided, ask: "Please provide a VIN, a US plate and state, or year, make, model, and trim (e.g., `/carsxe:dimensions 3TMKB5FNXRM012539`)."

3. Call the CarsXE `get_vehicle_dimensions` tool with only the set the user provided: `vin`; or `plate` and `state`; or `year`, `make`, `model`, and `trim`.

4. Present the results clearly:
   - Vehicle (year, make, model, trim)
   - Length, width, height, wheelbase, and ground clearance (inches); curb weight and GVWR (lbs); cargo volume and bed length if present
   - Body style, size class, parking category, weight class, and passenger capacity
   - Fuel economy and range, EV specs, towing, and payload if present

   A null value or `unknown` means the measurement is not known. Do not guess it.

5. Handle errors gracefully:
   - Ambiguous trim → the trim matches several styles. Show the trims that the tool lists and ask the user which one to retry with.
   - Not found → no match for the vehicle or plate, or no dimensions for the VIN. Suggest year, make, model, and trim.
   - Not enabled → vehicle dimensions are not enabled for the account.
   - Auth error → tell the user to run `/plugin configure carsxe@carsxe`. Never ask for the key in chat.

## Notes

- Costs 2 credits for a VIN or 7 credits for a plate. A year, make, model, and trim lookup is billed as a Year Make Model call. Only successful lookups are charged.
- For a photo of the plate use `/carsxe:classify`. For full specs use `/carsxe:specs`.
