---
name: vehicle-history
description: Retrieve a vehicle history report from a VIN using the CarsXE API. Use this when a user wants to know a car's history — accidents, title status, odometer readings, or whether it's been in a crash.
---

When the user asks about a vehicle's history, past accidents, or title status:

1. Call the CarsXE `get_vehicle_history` tool with `vin`.
2. Summarize the history report:
   - Title history (states)
   - Accident / damage records
   - Title status (clean, salvage, rebuilt, lemon)
   - Odometer history
   - Theft records
3. Clearly highlight any red flags (salvage title, accidents, odometer rollback).
4. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
