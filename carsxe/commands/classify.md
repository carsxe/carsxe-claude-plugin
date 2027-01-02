---
description: Get vehicle dimensions and class from a photo of a US license plate
argument-hint: "<IMAGE_URL>"
---

# CarsXE — Classify Vehicle from Plate Photo

Get a vehicle's measurements, parking category, and weight class from a photo of its US license plate using the CarsXE Vehicle Classify API.

## Steps

1. Parse $ARGUMENTS to get the image URL (required).
   Example: `/carsxe:classify https://example.com/us-plate.jpg`

2. If no image URL is provided, ask: "Please provide a publicly accessible image URL showing one US license plate (e.g., `/carsxe:classify https://example.com/us-plate.jpg`)."

3. Call the CarsXE `classify_vehicle_from_image` tool with `imageUrl`.

4. Present the result:
   - Vehicle (year, make, model, trim)
   - Body style, size class, parking category, weight class, and whether it is commercial
   - Length, width, height, wheelbase, and weights
   - Fuel economy, towing, and payload if present

5. Handle errors gracefully:
   - Unusable photo → the image is not available, or it does not show exactly one readable US plate. Suggest a clear photo of one plate.
   - Not found → no matching vehicle, plate, or dimensions
   - Not enabled → vehicle dimensions are not enabled for the account
   - Rate limit → too many photos without a usable plate. Wait before you try again.
   - Auth error → tell the user to run `/plugin configure carsxe@carsxe`. Never ask for the key in chat.

## Notes

- Costs 9 credits. Only successful lookups are charged.
- To read only the plate number use `/carsxe:plateocr`. If you already have the plate or VIN use `/carsxe:dimensions`.
