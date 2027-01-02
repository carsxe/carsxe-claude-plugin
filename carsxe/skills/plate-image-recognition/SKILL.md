---
name: plate-image-recognition
description: Extract a license plate number from an image URL using the CarsXE Plate Recognition API. Use this when a user shares a photo of a vehicle or license plate and wants to identify the plate number.
---

When the user shares an image containing a license plate and wants to extract the plate number:

1. Call the CarsXE `read_license_plate_from_image` tool with `imageUrl`.
2. Display the extracted plate number and confidence score.
3. Offer to immediately decode the plate using the plate-decoder skill.
4. If the image is unclear, suggest the user retry with a better photo.
5. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
