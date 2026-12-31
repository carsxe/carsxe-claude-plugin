---
name: vin-watchlist
description: Monitor VINs for new recalls, recall remedies, and value changes with webhooks using the CarsXE VIN Watchlist API. Use this when the user wants to watch or track vehicles over time, get alerts, or manage the VINs they already monitor.
---

<!--
Not released: VIN Watchlist is off in production, so these endpoints return 404.
Claude Code does not load the unreleased/ folder, so users do not see this file.
When Watchlist is on, move this file to skills/ and follow "Unreleased" in CLAUDE.md.
-->

When the user wants to monitor vehicles and get alerts by webhook:

1. **Register** 1 to 25 VINs. `events` is one or more of `recall_new`, `recall_remedy_available`, `value_shift`. `metadata` and `value_alert` are optional, and `value_alert` needs `value_shift`:
   ```
   POST https://api.carsxe.com/v1/watchlist/register?key={CARSXE_API_KEY}&source=claude_plugin
   Content-Type: application/json
   {"vins":["..."],"events":["recall_new"],"webhook_url":"https://..."}
   ```
   Show each `webhook_secret` and tell the user to store it safely. Tell the user that scheduled `value_shift` checks are billed as Market Value usage.
2. **List** monitored VINs. Pass `next_cursor` as `cursor` for the next page:
   ```
   GET https://api.carsxe.com/v1/watchlist?key={CARSXE_API_KEY}&source=claude_plugin[&limit={LIMIT}][&cursor={CURSOR}]
   ```
3. **Dashboard** with totals for the account:
   ```
   GET https://api.carsxe.com/v1/watchlist/dashboard?key={CARSXE_API_KEY}&source=claude_plugin
   ```
4. **Events** and their webhook deliveries, newest first:
   ```
   GET https://api.carsxe.com/v1/watchlist/events?key={CARSXE_API_KEY}&source=claude_plugin[&limit={LIMIT}][&cursor={CURSOR}]
   ```
5. **Test** the webhook of a registered VIN, at most once per minute:
   ```
   POST https://api.carsxe.com/v1/watchlist/test?key={CARSXE_API_KEY}&source=claude_plugin
   Content-Type: application/json
   {"vin":"..."}
   ```
6. **Unregister** (**destructive**) 1 to 25 VINs. It deletes the registrations and cancels their pending webhooks, and it cannot be undone. **Always ask for confirmation first:** show the exact VINs and wait for a clear yes in the user's next message, even if they already asked to remove them. Only then call:
   ```
   DELETE https://api.carsxe.com/v1/watchlist/unregister?key={CARSXE_API_KEY}&source=claude_plugin
   Content-Type: application/json
   {"vins":["..."]}
   ```
7. A 403 means that the account is not on credit billing. A 404 can mean that VIN Watchlist is not available.
8. If the API key is missing, tell the user to set the `CARSXE_API_KEY` environment variable.
