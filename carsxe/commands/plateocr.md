---
description: Extract a license plate number from a photo
argument-hint: "<IMAGE_URL>"
---

# CarsXE — Plate Image Recognition

Extract a license plate number from an image using the CarsXE Plate Recognition API.

## Steps

1. Parse $ARGUMENTS to get the image URL (required).
   Example: `/carsxe:plateocr https://example.com/plate-photo.jpg`

2. If no image URL is provided, ask: "Please provide a publicly accessible image URL containing a license plate (e.g., `/carsxe:plateocr https://example.com/plate-photo.jpg`)."

3. Call the CarsXE `read_license_plate_from_image` tool with `imageUrl`.

4. Present the result:
   - Extracted plate number
   - Country/region detected (if available)
   - Confidence score (if available)
   - Offer to immediately run `/carsxe:plate {extracted_plate} {country}` to decode the vehicle

5. Handle errors gracefully:
   - Image not readable → suggest a clearer photo with the plate visible and well-lit
   - No plate detected → suggest retrying with a straight-on angle
   - Auth error → tell the user to run `/plugin configure carsxe@carsxe`. Never ask for the key in chat.
