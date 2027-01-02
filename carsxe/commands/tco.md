---
description: Project the total cost of owning a vehicle
argument-hint: "<VIN> <ZIP> <ANNUAL_MILES> [YEARS]"
---

# CarsXE — Total Cost of Ownership (TCO)

Project what a vehicle costs to own using the CarsXE Vehicle TCO API.

## Steps

1. Parse $ARGUMENTS to extract:
   - `vin` (required): 17-character VIN
   - `zip` (required): 5-digit US ZIP code. Keep leading zeros.
   - `annual_miles` (required): miles driven per year, 0 to 1,000,000
   - `years` (optional): years to project, 1 to 30 (default 5)

   Example: `/carsxe:tco 4T1BF1FK6HU280187 20878 12000 5`

2. If `vin`, `zip`, or `annual_miles` are missing, ask: "Please provide a VIN, ZIP code, and annual miles (e.g., `/carsxe:tco 4T1BF1FK6HU280187 20878 12000`)."

3. Call the CarsXE `get_vehicle_tco` tool with `vin`, `zip` (a string), `annual_miles`, and optional `years`.

4. Present the results clearly (all amounts are US dollars):
   - Vehicle (year, make, model, trim)
   - `tco_summary`: total cost, monthly average, cost per mile, and how it compares with its segment
   - `cost_breakdown`: depreciation, fuel, insurance, maintenance, and registration fees, each with its total and share
   - `ev_comparison` if it is not null: the EV, its total cost, and `delta_vs_input` (EV total minus this vehicle's total)

5. Handle errors gracefully (invalid input, vehicle not found, insufficient credits, auth error). If the vehicle's specs or MSRP are not sufficient for a projection, the call is not billed. TCO must be enabled for the account.

## Notes

- Costs 25 credits.
- The numbers are projections, not quotes. Tell the user so.
