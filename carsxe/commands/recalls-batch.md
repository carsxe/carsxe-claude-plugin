---
description: Check recalls for up to 10,000 VINs in bulk
argument-hint: "submit|status|results|download ..."
---

# CarsXE — Recalls Batch

Submit and retrieve bulk safety-recall checks for up to 10,000 VINs using the CarsXE Recalls Batch API.

## Steps

1. Parse $ARGUMENTS to extract the action as the first token:
   - `submit` — start a batch
   - `status` — poll a batch
   - `results` — read the completed results
   - `download` — download completed results as CSV

   Examples:
   - `/carsxe:recalls-batch submit 1HGBH41JXMN109186 5YJSA1E26HF000001`
   - `/carsxe:recalls-batch status brb_mnablbn7_wvbaqv`
   - `/carsxe:recalls-batch results brb_mnablbn7_wvbaqv`
   - `/carsxe:recalls-batch download brb_mnablbn7_wvbaqv`

2. If no action is provided, ask: "Please provide an action: `submit`, `status`, `results`, or `download` (e.g., `/carsxe:recalls-batch submit 1HGBH41JXMN109186`)."

3. **submit**
   - Parse remaining arguments as:
     - one or more 17-character VINs
     - optional `csv=<inline CSV>`
     - optional `csvUrl=<HTTPS URL>`
     - optional `webhookUrl=<HTTPS URL>`
   - Provide at least one of VINs, `csv`, or `csvUrl`. Combined unique VIN count must not exceed 10,000.
   - Call the CarsXE `submit_recalls_batch` tool with only the fields that were provided: `vins`, `csv`, `csvUrl`, and `webhookUrl`.
   - Present `batchId`, `status`, `totalVins`, `processedVins`, `hitCount`, and timestamps.
   - If status is still `uploading` or `processing`, tell the user to poll with `/carsxe:recalls-batch status <batchId>` every 30–60 seconds (typical turnaround is 30–60 minutes unless all VINs are cached).

4. **status**
   - Parse `batchId` (required).
   - Call the CarsXE `get_recalls_batch_status` tool with `batchId`.
   - Present status (`uploading` | `processing` | `completed` | `partial` | `failed`), progress (`processedVins` / `totalVins`), `hitCount`, `hitRate`, and `errorMessage` if failed.
   - If `completed` or `partial`, offer `/carsxe:recalls-batch results <batchId>`.

5. **results**
   - Parse `batchId` (required).
   - Call the CarsXE `get_recalls_batch_results` tool with `batchId`.
   - Present job summary, then each VIN: `hasRecalls`, `recallCount`, and recall titles / NHTSA numbers / remedy status.
   - If the batch is still processing, tell the user to wait and re-check status.

6. **download**
   - Parse `batchId` (required).
   - Call the CarsXE `download_recalls_batch` tool with `batchId`. It returns CSV text.
   - Save or display the CSV. If still processing, tell the user to wait.

7. Handle errors gracefully (missing VINs, invalid VIN, batch not found, auth error).

## Notes

- For a single VIN use `/carsxe:recalls`. For year/make/model with no VIN use `/carsxe:recalls-ymm`.
- `csvUrl` must be HTTPS and hosted on an allowed provider (Google Sheets, GCS, S3, Dropbox, Azure Blob, DigitalOcean Spaces, Box). Max file size: 5 MB.
