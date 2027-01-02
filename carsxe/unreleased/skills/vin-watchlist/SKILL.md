---
name: vin-watchlist
description: Monitor VINs for new recalls, recall remedies, and value changes with webhooks using the CarsXE VIN Watchlist API. Use this when the user wants to watch or track vehicles over time, get alerts, or manage the VINs they already monitor.
---

<!--
Not released: VIN Watchlist is off in production, so its MCP tools are hidden.
Claude Code does not load the unreleased/ folder, so users do not see this file.
When Watchlist is on, move this file to skills/ and follow "Unreleased" in CLAUDE.md.
-->

When the user wants to monitor vehicles and get alerts by webhook:

1. **Register** 1 to 25 VINs. `events` is one or more of `recall_new`, `recall_remedy_available`, `value_shift`. `metadata` and `value_alert` are optional, and `value_alert` needs `value_shift`. Call the CarsXE `register_watchlist_vins` tool with only the fields that were provided: `vins`, `events`, `webhook_url`, `metadata`, and `value_alert` (an object with `interval_days`, `threshold_percent`, and `comparison_days`).
   Show each `webhook_secret` and tell the user to store it safely. Tell the user that scheduled `value_shift` checks are billed as Market Value usage.
2. **List** monitored VINs. Pass `next_cursor` as `cursor` for the next page. Call the CarsXE `list_watchlist_vins` tool with optional `limit` (1 to 250) and `cursor`.
3. **Dashboard** with totals for the account. Call the CarsXE `get_watchlist_dashboard` tool.
4. **Events** and their webhook deliveries, newest first. Call the CarsXE `list_watchlist_events` tool with optional `limit` (1 to 250) and `cursor`.
5. **Test** the webhook of a registered VIN, at most once per minute. Call the CarsXE `send_watchlist_test_event` tool with `vin`.
6. **Unregister** (**destructive**) 1 to 25 VINs. It deletes the registrations and cancels their pending webhooks, and it cannot be undone. **Always ask for confirmation first:** show the exact VINs and wait for a clear yes in the user's next message, even if they already asked to remove them. Only then call the CarsXE `unregister_watchlist_vins` tool with `vins`.
7. VIN Watchlist needs an account on credit billing. If its tools are missing, it is not available yet.
8. If the tool is not available or reports an API key problem, tell the user to run `/plugin configure carsxe@carsxe` and save their key there. Never ask for the key in chat.
