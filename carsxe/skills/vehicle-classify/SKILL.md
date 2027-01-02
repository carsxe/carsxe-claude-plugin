---
name: vehicle-classify
description: Classify a vehicle by size, parking category, and weight class from a photo of its US license plate using the CarsXE Vehicle Classify API. Use this when the user shares an image URL of a vehicle with a visible US plate and wants its dimensions or class, not just the plate number.
---

When the user shares a photo of a vehicle with a US license plate and wants its size, parking category, or weight class:

1. Call the CarsXE `classify_vehicle_from_image` tool with `imageUrl` (costs 9 credits).
2. Present the vehicle, body style, parking category, weight class, and measurements (inches, lbs). Null or `unknown` means not known; do not guess.
3. If the photo does not show exactly one readable US plate, suggest a clearer photo of one plate.
4. If the user only wants the plate number, use the plate-image-recognition skill. If they already have a VIN or plate, use the vehicle-dimensions skill.
5. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
