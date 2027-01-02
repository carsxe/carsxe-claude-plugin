---
description: Get the current market value of a vehicle
argument-hint: "<VIN> [STATE] [MILEAGE] [CONDITION]"
---

# CarsXE — Market Value

Get the current market value of a vehicle using the VIN provided in $ARGUMENTS.

## Steps

1. Parse $ARGUMENTS to extract the VIN (required).
2. If no VIN is provided, ask: "Please provide a VIN to get the market value (e.g., `/carsxe:value WBAFR7C57CC811956`)."
3. Parse $ARGUMENTS for optional parameters: `state` (US state code), `mileage` (numeric), `condition` (excellent/clean/average/rough).
4. Call the CarsXE `get_market_value` tool with `vin`, and `state`, `mileage`, and `condition` if provided.
5. Present the results in a clear format:
   - Current estimated market value
   - Value range (low / average / high) if available
   - Historical value trend if available
   - Vehicle summary (year, make, model)
6. Handle errors gracefully (invalid VIN, no data found, auth error).
