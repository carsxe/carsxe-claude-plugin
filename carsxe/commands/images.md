---
description: Find photos of a vehicle by make and model
argument-hint: "<MAKE> <MODEL> [YEAR]"
---

# CarsXE — Vehicle Images

Retrieve images for a vehicle using the CarsXE Images API.

## Steps

1. Parse $ARGUMENTS to extract:
   - `make` (required): vehicle manufacturer (e.g., BMW, Ford, Toyota)
   - `model` (required): vehicle model (e.g., X5, Mustang, Camry)
   - `year` (optional): 4-digit year (e.g., 2019)
   - `trim` (optional): specific trim level (e.g., Sport, Limited)
   - `color` (optional): vehicle color (e.g., red, black)
   - `transparent` (optional): `true` to return transparent background images
   - `angle` (optional): `front`, `side`, or `back`
   - `photoType` (optional): `interior`, `exterior`, or `engine`
   - `size` (optional): `Small`, `Medium`, `Large`, `Wallpaper`, or `All`
   - `license` (optional): `Public`, `Share`, `ShareCommercially`, `Modify`, or `ModifyCommercially`

   Example: `/carsxe:images BMW X5 2019`

2. If `make` or `model` are missing, ask the user to provide them.

3. Call the CarsXE `get_vehicle_images` tool with `make`, `model`, and any of `year`, `trim`, `color`, `transparent`, `angle`, `photoType`, `size`, and `license` that the user specified.

4. Present the results:
   - List all returned image URLs
   - Display each image inline if the environment supports it
   - Label each image with angle/type if available

5. Handle errors gracefully (no images found, invalid params, auth error).
