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

3. Make an HTTP GET request:

   ```
   GET https://api.carsxe.com/v1/vehicle/tco?key=<CARSXE_API_KEY>&vin=<VIN>&zip=<ZIP>&annual_miles=<ANNUAL_MILES>&source=claude_plugin[&years=<YEARS>]
   ```

   Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`.

4. Present the results clearly (all amounts are US dollars):
   - Vehicle (year, make, model, trim)
   - `tco_summary`: total cost, monthly average, cost per mile, and how it compares with its segment
   - `cost_breakdown`: depreciation, fuel, insurance, maintenance, and registration fees, each with its total and share
   - `ev_comparison` if it is not null: the EV, its total cost, and `delta_vs_input` (EV total minus this vehicle's total)

5. Handle errors gracefully (invalid input, vehicle not found, insufficient credits, auth error). A 422 means the vehicle's specs or MSRP are not sufficient for a projection; it is not billed. A 403 means TCO is not enabled for the account.

## Notes

- Costs 25 credits.
- The numbers are projections, not quotes. Tell the user so.
