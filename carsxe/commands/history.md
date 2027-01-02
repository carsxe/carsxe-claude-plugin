---
description: Get the history report for a VIN
argument-hint: "<VIN>"
---

# CarsXE — Vehicle History

Retrieve the history report for a vehicle using the VIN provided in $ARGUMENTS.

## Steps

1. Parse $ARGUMENTS to extract the VIN.
2. If no VIN is provided, ask: "Please provide a VIN to look up the vehicle history."
3. Call the CarsXE `get_vehicle_history` tool with `vin`.
4. Present the history report clearly:
   - Title history (states)
   - Accident / damage records
   - Title status (clean, salvage, rebuilt, etc.)
   - Odometer readings over time
   - Service & maintenance records (if available)
   - Theft records
5. Flag any red flags prominently (e.g., salvage title, multiple accidents).
6. Handle errors gracefully.
