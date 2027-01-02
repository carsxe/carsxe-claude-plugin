---
name: year-make-model
description: Look up vehicle data by Year, Make, and Model using the CarsXE YMM API. Use this when a user doesn't have a VIN but knows the year, make, and model of a vehicle and wants specs, trims, or features.
---

When the user wants to browse available years, makes, models, or trims (dropdowns, "which years was X sold"), use the ymm-options skill instead of this specs lookup.

When the user asks about a vehicle by year, make, and model (without a VIN):

1. Call the CarsXE `get_year_make_model` tool with `year`, `make`, `model`, and `trim` if the user specified it.
2. Present available trims, engine options, features, and specs.
3. If the user didn't specify a trim, list all available trims for that year/make/model.
4. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
