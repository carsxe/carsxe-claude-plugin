---
description: Monitor VINs for new recalls, recall remedies, and value changes
argument-hint: "register|list|unregister|dashboard|test|events ..."
---

# CarsXE — VIN Watchlist

<!--
Not released: VIN Watchlist is off in production, so its MCP tools are hidden.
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
   - Call the CarsXE `register_watchlist_vins` tool with only the fields that were provided: `vins`, `events`, `webhook_url`, `metadata`, and `value_alert` (an object with `interval_days`, `threshold_percent`, and `comparison_days`).
   - Present each registration with its `webhook_secret`. Tell the user to store the secret safely, because they need it to verify webhooks.

4. **list**
   - Call the CarsXE `list_watchlist_vins` tool with optional `limit` (1 to 250) and `cursor`.
   - Present each VIN with its vehicle, events, webhook URL, and webhook health. If `next_cursor` is not null, offer the next page.

5. **unregister** (destructive)
   - Parse 1 to 25 VINs (required). Never choose the VINs yourself.
   - **Always ask for confirmation first.** Show the exact VINs and say: "This deletes these registrations and cancels their pending webhooks. It cannot be undone. Continue?" Wait for a clear yes in the user's next message. The command itself is not a confirmation. If the answer is anything else, stop.
   - Only after the user confirms, call the CarsXE `unregister_watchlist_vins` tool with `vins`.
   - Present `removed`, the number of registrations deleted. VINs that are not on the watchlist are ignored.

6. **dashboard**
   - Call the CarsXE `get_watchlist_dashboard` tool.
   - Present the number of monitored VINs, open recalls by severity and remedy status, value alerts in the last 30 days, and webhook health.

7. **test**
   - Parse `vin` (required). It must already be on the watchlist.
   - Call the CarsXE `send_watchlist_test_event` tool with `vin`.
   - Present `event_id` and `delivery_status`. Only one test event per minute is allowed.

8. **events**
   - Call the CarsXE `list_watchlist_events` tool with optional `limit` (1 to 250) and `cursor`.
   - Present each event, newest first: type, VIN, details, delivery status, attempts, and HTTP status. If `next_cursor` is not null, offer the next page.

9. Handle errors gracefully (invalid VIN, auth error). VIN Watchlist needs an account on credit billing. If its tools are missing, it is not available yet.

## Notes

- Registering a VIN again updates it. A new webhook URL creates a new secret.
- Scheduled `value_shift` checks are billed as Market Value usage until the VIN is unregistered.
