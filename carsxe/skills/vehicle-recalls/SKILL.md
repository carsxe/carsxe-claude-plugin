---
name: vehicle-recalls
description: Check for open safety recalls on a vehicle using the CarsXE API. Use this when a user asks whether a car has any recalls, safety issues, or wants to know if their vehicle needs a recall repair.
---

When the user asks about recalls or safety issues:

- If they have a VIN, call the CarsXE `get_vehicle_recalls` tool with `vin`.
- If they have year/make/model but no VIN, use the recalls-ymm skill instead.
- If they have many VINs (fleet, inventory, CSV), use the recalls-batch skill.

1. Present recall details:
   - Total number of open recalls
   - For each recall: campaign number, component, defect description, remedy status
2. If no recalls exist, clearly confirm the vehicle has no open recalls.
3. Emphasize any safety-critical recalls.
4. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
