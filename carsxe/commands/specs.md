---
description: Decode a VIN into full vehicle specifications
argument-hint: "<VIN>"
---

# CarsXE — Vehicle Specifications (VIN Decoder)

Decode the VIN provided in $ARGUMENTS using the CarsXE Specifications API.

## Steps

1. Parse $ARGUMENTS to extract `vin` (required): 17-character alphanumeric string.

2. If no VIN is provided, ask: "Please provide a VIN to decode (e.g., `/carsxe:specs WBAFR7C57CC811956`)."

3. Call the CarsXE `get_vehicle_specs` tool with `vin`.

4. Present the response in a clean, readable format including:
   - Make, Model, Year, Trim
   - Engine details (type, cylinders, displacement, horsepower)
   - Transmission & drivetrain
   - Fuel type & economy
   - Body style & dimensions
   - Equipment & features (if available)

5. Handle errors gracefully (invalid VIN, missing API key, etc.).

## Notes

- A valid VIN is exactly 17 characters (letters and numbers, no I, O, or Q).
