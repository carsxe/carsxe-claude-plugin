---
name: plate-decoder
description: Look up vehicle information from a license plate number using the CarsXE API. Use this when a user mentions a license plate and wants to know what vehicle it belongs to.
---

When the user provides a license plate number:

1. Extract the following from the user's message:
   - `plate` (required): the license plate number — if not provided, alert the user:
     > "Please provide a license plate number."
   - `country` (required): ISO 3166-1 alpha-2 country code (e.g., `US`, `AU`, `GB`) — if not provided, alert the user:
     > "Please provide a country code (e.g., US, AU, GB)."
   - `state`: state or province code (e.g., `CA`, `NSW`, `ON`). Required for US, Australian, and Canadian plates. If it is missing for one of these, alert the user:
     > "Please provide a state code (e.g., CA, NY, TX)."
   - `district` (optional): district of the registration. Required for Pakistan plates from Khyber-Pakhtunkhwa.

2. Do not call the tool until all required fields are provided.

3. Call the CarsXE `decode_license_plate` tool with `plate`, `country`, and, if the user provided them, `state` and `district`.

4. Present the results: vehicle Make, Model, Year, VIN (if returned), and registration info.

5. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
