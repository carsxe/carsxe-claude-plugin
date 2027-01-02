---
name: vehicle-images
description: Retrieve images of a vehicle by make, model, and year using the CarsXE API. Use this when a user wants to see what a vehicle looks like or asks for photos of a specific car.
---

When the user asks to see images or photos of a vehicle (by make, model, year):

1. Call the CarsXE `get_vehicle_images` tool with `make`, `model`, and any of `year`, `trim`, `color`, `transparent`, `angle`, `photoType`, `size`, and `license` that the user specified.
2. Display the returned image URLs, rendering them inline if the environment supports it.
3. Label images by type/angle if available.
4. If make/model/year are not all available, ask the user for the missing info before calling the API.
5. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
