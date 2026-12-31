---
name: vehicle-dimensions
description: Get a vehicle's length, width, height, weight, parking category, weight class, and towing capacity using the CarsXE Vehicle Dimensions API. Use this when the user asks how big or heavy a vehicle is, or whether it fits a garage, parking space, or weight limit.
---

When the user asks about a vehicle's size, weight, parking category, or weight class:

1. Identify the vehicle in exactly one way: a VIN; a US plate and state; or year, make, model, and trim (all four).
2. Call the CarsXE Vehicle Dimensions API with that set only, and URL-encode the values (2 credits for a VIN, 7 credits for a plate):
   ```
   GET https://api.carsxe.com/v1/vehicle/dimensions?key={CARSXE_API_KEY}&vin={VIN}&source=claude_plugin
   GET https://api.carsxe.com/v1/vehicle/dimensions?key={CARSXE_API_KEY}&plate={PLATE}&state={STATE}&source=claude_plugin
   GET https://api.carsxe.com/v1/vehicle/dimensions?key={CARSXE_API_KEY}&year={YEAR}&make={MAKE}&model={MODEL}&trim={TRIM}&source=claude_plugin
   ```
3. Present the measurements (inches, lbs), body style, parking category, and weight class, plus towing and payload if relevant. Null or `unknown` means not known; do not guess.
4. On a 409 the trim matches several styles: show `trim_options` and ask the user which one to use.
5. If the user has a photo of the plate, use the vehicle-classify skill instead.
6. If the API key is missing, tell the user to set the `CARSXE_API_KEY` environment variable.
