---
description: Extract a VIN from a photo
argument-hint: "<IMAGE_URL>"
---

# CarsXE — VIN OCR (Extract VIN from Image)

Extract a VIN from an image using the CarsXE VIN OCR API.

## Steps

1. Parse $ARGUMENTS to get the image URL (required).
   Example: `/carsxe:ocr https://example.com/vin-photo.jpg`

2. If no image URL is provided, ask: "Please provide a publicly accessible image URL containing a VIN (e.g., `/carsxe:ocr https://example.com/vin-photo.jpg`)."

3. Call the CarsXE `extract_vin_from_image` tool with `imageUrl`.

4. Present the result:
   - Extracted VIN
   - Confidence score (if available)
   - Offer to immediately run `/carsxe:specs {extracted_vin}` to decode the full vehicle specs

5. Handle errors gracefully:
   - Image not readable or too low quality → suggest the user try a clearer photo
   - No VIN detected → suggest retrying with a better angle or lighting
   - Auth error → tell the user to run `/plugin configure carsxe@carsxe`. Never ask for the key in chat.
