---
name: vehicle-dimensions
description: Get a vehicle's length, width, height, weight, parking category, weight class, and towing capacity using the CarsXE Vehicle Dimensions API. Use this when the user asks how big or heavy a vehicle is, or whether it fits a garage, parking space, or weight limit.
---

When the user asks about a vehicle's size, weight, parking category, or weight class:

1. Identify the vehicle in exactly one way: a VIN; a US plate and state; or year, make, model, and trim (all four).
2. Call the CarsXE `get_vehicle_dimensions` tool with only the set the user provided: `vin`; or `plate` and `state`; or `year`, `make`, `model`, and `trim` (2 credits for a VIN, 7 credits for a plate).
3. Present the measurements (inches, lbs), body style, parking category, and weight class, plus towing and payload if relevant. Null or `unknown` means not known; do not guess.
4. If the trim matches several styles, show the trims that the tool lists and ask the user which one to use.
5. If the user has a photo of the plate, use the vehicle-classify skill instead.
6. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
