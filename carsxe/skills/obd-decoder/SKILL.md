---
name: obd-decoder
description: Decode an OBD-II diagnostic trouble code (DTC) using the CarsXE API. Use this when a user mentions a check engine light code, DTC, or OBD code like P0300, C1234, B0001, or U0100.
---

When the user mentions an OBD/DTC code and wants to know what it means:

1. Call the CarsXE `decode_obd_code` tool with `code`.
2. Present the decoded fault clearly: code, description, system affected, possible causes, and suggested fixes.
3. Add context on severity — whether it requires immediate attention or can wait.
4. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
