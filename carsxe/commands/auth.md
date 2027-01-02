---
description: Check that the CarsXE API key saved in the plugin settings works
---

# CarsXE — Check API Key

Check the CarsXE API key that the user saved in the plugin settings. Claude Code stores the key and sends it only to the CarsXE MCP server.

Never ask for the key in chat, print it, or write it to a file. If $ARGUMENTS contains a key, do not use or repeat it. Tell the user to save it with the steps below.

## Steps

1. Call the CarsXE `get_recalls_batch_status` tool with `batchId` set to `key-check`. This batch does not exist. The API checks the key before it looks for the batch, so this tests the key and is not billed.

2. Read the result:
   - "Batch not found" → the key works. Tell the user: "Your CarsXE API key works. You can now use all `/carsxe:*` commands."
   - The key was not found, is disabled, or is missing → the key does not work. Go to step 3.
   - The account is not active → show the message from the tool.
   - The tool is not available → the server is not connected. Go to step 3.
   - Anything else → show the message. Do not say that the key is valid or invalid.

3. Tell the user how to save the key:
   1. Get an API key from the [CarsXE dashboard](https://api.carsxe.com/dashboard/developer).
   2. Run `/plugin configure carsxe@carsxe` and paste the key in the **CarsXE API key** field.
   3. Run `/reload-plugins`, then `/carsxe:auth` again.
