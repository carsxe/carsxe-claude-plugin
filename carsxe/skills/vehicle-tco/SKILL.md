---
name: vehicle-tco
description: Project the total cost of ownership of a vehicle (depreciation, fuel, insurance, maintenance, registration) from its VIN using the CarsXE Vehicle TCO API. Use this when the user asks what a car costs to own or run over time, its cost per mile, or how it compares with an EV.
---

When the user asks what a vehicle costs to own or run and has a VIN:

1. Make sure you have the 5-digit US ZIP code and the miles driven per year. Ask for them if they are missing; do not guess. `years` is optional (1 to 30, default 5).
2. Call the CarsXE `get_vehicle_tco` tool with `vin`, `zip` (a string), `annual_miles`, and optional `years` (costs 25 credits).
3. Present the total cost, monthly average, and cost per mile, then the breakdown: depreciation, fuel, insurance, maintenance, and registration fees.
4. If `ev_comparison` is not null, show the EV and how much more or less it costs.
5. Make clear that these are projections in US dollars, not quotes.
6. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
