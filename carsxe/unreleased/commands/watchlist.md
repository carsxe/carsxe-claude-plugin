# CarsXE — VIN Watchlist

<!--
Not released: VIN Watchlist is off in production, so these endpoints return 404.
Claude Code does not load the unreleased/ folder, so users do not see this file.
When Watchlist is on, move this file to commands/ and follow "Unreleased" in CLAUDE.md.
-->

Monitor VINs for new recalls, recall remedies, and value changes using the CarsXE VIN Watchlist API.

## Steps

1. Parse $ARGUMENTS to extract the action as the first token:
   - `register` — start or update monitoring
   - `list` — list monitored VINs
   - `unregister` — **destructive:** stop monitoring and delete registrations
   - `dashboard` — summary for the account
   - `test` — send a test event to a VIN's webhook
   - `events` — list recent events and webhook deliveries

   Examples:
   - `/carsxe:watchlist register 1HGCV1F34LA000001 events=recall_new,value_shift webhookUrl=https://example.com/hook`
   - `/carsxe:watchlist list`
   - `/carsxe:watchlist unregister 1HGCV1F34LA000001`
   - `/carsxe:watchlist dashboard`
   - `/carsxe:watchlist test 1HGCV1F34LA000001`
   - `/carsxe:watchlist events`

2. If no action is provided, ask: "Please provide an action: `register`, `list`, `unregister`, `dashboard`, `test`, or `events` (e.g., `/carsxe:watchlist list`)."

3. **register**
   - Parse remaining arguments as:
     - 1 to 25 17-character VINs (required)
     - `events=` (required): one or more of `recall_new`, `recall_remedy_available`, `value_shift`
     - `webhookUrl=<HTTPS URL>` (required): public HTTPS URL on port 443
     - optional `metadata=<JSON object>`, sent back with every event
     - optional value alert settings, only with `value_shift`: `interval_days` (1 to 30), `threshold_percent` (0.01 to 100), `comparison_days` (1 to 90, at least `interval_days`)
   - Make an HTTP **POST** request:
     - **URL:** `https://api.carsxe.com/v1/watchlist/register?key=<CARSXE_API_KEY>&source=claude_plugin`
     - **Headers:** `Content-Type: application/json`
     - **Body (JSON):** include only the fields that were provided:
       ```json
       {
         "vins": ["<VIN>", "..."],
         "events": ["recall_new", "value_shift"],
         "webhook_url": "<URL>",
         "metadata": { "fleet_id": "<ID>" },
         "value_alert": { "interval_days": 1, "threshold_percent": 5, "comparison_days": 30 }
       }
       ```
   - Present each registration with its `webhook_secret`. Tell the user to store the secret safely, because they need it to verify webhooks.

4. **list**
   - Make an HTTP GET request. `limit` (1 to 250) and `cursor` are optional:
     ```
     GET https://api.carsxe.com/v1/watchlist?key=<CARSXE_API_KEY>&source=claude_plugin[&limit=<LIMIT>][&cursor=<CURSOR>]
     ```
   - Present each VIN with its vehicle, events, webhook URL, and webhook health. If `next_cursor` is not null, offer the next page.

5. **unregister** (destructive)
   - Parse 1 to 25 VINs (required). Never choose the VINs yourself.
   - **Always ask for confirmation first.** Show the exact VINs and say: "This deletes these registrations and cancels their pending webhooks. It cannot be undone. Continue?" Wait for a clear yes in the user's next message. The command itself is not a confirmation. If the answer is anything else, stop.
   - Only after the user confirms, make an HTTP **DELETE** request:
     - **URL:** `https://api.carsxe.com/v1/watchlist/unregister?key=<CARSXE_API_KEY>&source=claude_plugin`
     - **Headers:** `Content-Type: application/json`
     - **Body (JSON):**
       ```json
       {
         "vins": ["<VIN>", "..."]
       }
       ```
   - Present `removed`, the number of registrations deleted. VINs that are not on the watchlist are ignored.

6. **dashboard**
   - Make an HTTP GET request:
     ```
     GET https://api.carsxe.com/v1/watchlist/dashboard?key=<CARSXE_API_KEY>&source=claude_plugin
     ```
   - Present the number of monitored VINs, open recalls by severity and remedy status, value alerts in the last 30 days, and webhook health.

7. **test**
   - Parse `vin` (required). It must already be on the watchlist.
   - Make an HTTP **POST** request:
     - **URL:** `https://api.carsxe.com/v1/watchlist/test?key=<CARSXE_API_KEY>&source=claude_plugin`
     - **Headers:** `Content-Type: application/json`
     - **Body (JSON):**
       ```json
       {
         "vin": "<VIN>"
       }
       ```
   - Present `event_id` and `delivery_status`. Only one test event per minute is allowed (429).

8. **events**
   - Make an HTTP GET request. `limit` (1 to 250) and `cursor` are optional:
     ```
     GET https://api.carsxe.com/v1/watchlist/events?key=<CARSXE_API_KEY>&source=claude_plugin[&limit=<LIMIT>][&cursor=<CURSOR>]
     ```
   - Present each event, newest first: type, VIN, details, delivery status, attempts, and HTTP status. If `next_cursor` is not null, offer the next page.

9. Replace `<CARSXE_API_KEY>` with the value of the environment variable `CARSXE_API_KEY`. Handle errors gracefully (invalid VIN, auth error). A 403 means that the account is not on credit billing. A 404 can mean that VIN Watchlist is not available.

## Notes

- Registering a VIN again updates it. A new webhook URL creates a new secret.
- Scheduled `value_shift` checks are billed as Market Value usage until the VIN is unregistered.
