---
name: recalls-batch
description: Submit and retrieve bulk safety-recall checks for many VINs using the CarsXE Recalls Batch API. Use this when the user wants to check recalls for a fleet, inventory list, CSV of VINs, or more than a handful of vehicles at once.
---

When the user wants bulk recall checks (many VINs, a fleet, a CSV, or a spreadsheet):

1. **Submit** — send at least one of `vins`, `csv`, or `csvUrl` (max 10,000 unique VINs). Call the CarsXE `submit_recalls_batch` tool with only the fields that were provided: `vins`, `csv`, `csvUrl`, and `webhookUrl`.
   Return `batchId` and current `status`.
2. **Status** — poll until `completed`, `partial`, or `failed` (every 30–60 seconds; full processing often takes 30–60 minutes unless all VINs are cached). Call the CarsXE `get_recalls_batch_status` tool with `batchId`.
3. **Results** once complete. Call the CarsXE `get_recalls_batch_results` tool with `batchId`.
4. **Download** (CSV) if the user wants a file. Call the CarsXE `download_recalls_batch` tool with `batchId`.
5. For a single VIN use the vehicle-recalls skill. For year/make/model with no VIN use the recalls-ymm skill.
6. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
