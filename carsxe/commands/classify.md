# CarsXE — Classify Vehicle from Plate Photo

Get a vehicle's measurements, parking category, and weight class from a photo of its US license plate using the CarsXE Vehicle Classify API.

## Steps

1. Parse $ARGUMENTS to get the image URL (required).
   Example: `/carsxe:classify https://example.com/us-plate.jpg`

2. If no image URL is provided, ask: "Please provide a publicly accessible image URL showing one US license plate (e.g., `/carsxe:classify https://example.com/us-plate.jpg`)."

3. Make an HTTP **POST** request:
   - **URL:** `https://api.carsxe.com/v1/vehicle/classify?key=<CARSXE_API_KEY>&source=claude_plugin`
   - **Headers:** `Content-Type: application/json`
   - **Body (JSON):**
     ```json
     {
       "upload_url": "<IMAGE_URL>"
     }
     ```
     Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`.

4. Present the result:
   - Vehicle (year, make, model, trim)
   - Body style, size class, parking category, weight class, and whether it is commercial
   - Length, width, height, wheelbase, and weights
   - Fuel economy, towing, and payload if present

5. Handle errors gracefully:
   - 422 → the image is not available, or it does not show exactly one readable US plate. Suggest a clear photo of one plate.
   - 404 → no matching vehicle, plate, or dimensions
   - 403 → vehicle dimensions are not enabled for the account
   - 429 → too many photos without a usable plate. Wait for the `Retry-After` time.
   - Auth error → remind the user to set the `CARSXE_API_KEY` environment variable

## Notes

- Costs 9 credits. Only successful lookups are charged.
- To read only the plate number use `/carsxe:plateocr`. If you already have the plate or VIN use `/carsxe:dimensions`.
