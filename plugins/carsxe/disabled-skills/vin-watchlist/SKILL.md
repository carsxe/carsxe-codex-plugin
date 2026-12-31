---
name: vin-watchlist
description: Monitor VINs for new recalls, recall remedies, and value changes through webhooks using the CarsXE VIN Watchlist API. Use this when a user wants to register, list, test, or stop monitoring VINs, or see watchlist events.
license: MIT
version: 1.0.0
author: CarsXE
---

<!--
Disabled: VIN Watchlist is not on in production yet, so every call returns 404.
Codex only loads skills from ../../skills/, so this file stays hidden.
To release it, move this folder to skills/ and follow "Codex plugin endpoint coverage"
in the CarsXE monorepo's integrations/README.md.
-->

When the user wants to monitor VINs or manage their watchlist:

1. **Register** — add or update 1–25 `vins`:
   ```
   POST https://api.carsxe.com/v1/watchlist/register?key={CARSXE_API_KEY}&source=codex_plugin
   Content-Type: application/json
   {"vins":["..."],"events":["recall_new","recall_remedy_available","value_shift"],"webhook_url":"...","value_alert":{"interval_days":1,"threshold_percent":5,"comparison_days":30},"metadata":{}}
   ```
   `vins`, `events` (at least one), and `webhook_url` (public HTTPS URL on port 443) are required. `value_alert` is only allowed with `value_shift`, and `metadata` is an optional JSON object. Include only provided fields.
   Before registering with `value_shift`, tell the user that its scheduled checks are billed as Market Value usage.
   Each registration returns a `webhook_secret`. Tell the user to store it safely: it verifies webhook signatures.
2. **List** monitored VINs:
   ```
   GET https://api.carsxe.com/v1/watchlist?key={CARSXE_API_KEY}&source=codex_plugin[&limit={LIMIT}][&cursor={CURSOR}]
   ```
   `limit` is 1–250 (default 100). If `next_cursor` is not null, pass it as `cursor` to get the next page.
3. **Dashboard** — fleet totals, recall exposure, recent value alerts, and webhook health:
   ```
   GET https://api.carsxe.com/v1/watchlist/dashboard?key={CARSXE_API_KEY}&source=codex_plugin
   ```
4. **Events** — payloads and webhook delivery status, newest first, with the same paging as List:
   ```
   GET https://api.carsxe.com/v1/watchlist/events?key={CARSXE_API_KEY}&source=codex_plugin[&limit={LIMIT}][&cursor={CURSOR}]
   ```
5. **Test** — queue a test webhook for one registered VIN (at most one per minute):
   ```
   POST https://api.carsxe.com/v1/watchlist/test?key={CARSXE_API_KEY}&source=codex_plugin
   Content-Type: application/json
   {"vin":"..."}
   ```
6. **Unregister — DESTRUCTIVE.** This stops monitoring 1–25 VINs and cancels their pending webhooks.
   **Never send this request without confirmation.** First show the exact VINs and ask:
   > "This will permanently remove these VINs from your watchlist and cancel their pending webhooks. Do you want to continue?"

   Only after the user clearly says yes to that exact list:
   ```
   DELETE https://api.carsxe.com/v1/watchlist/unregister?key={CARSXE_API_KEY}&source=codex_plugin
   Content-Type: application/json
   {"vins":["..."]}
   ```
   Report `removed`. VINs that were not on the watchlist are ignored.
7. HTTP 404 means VIN Watchlist is unavailable (or, for Test, that the VIN is not registered). HTTP 403 means the key or account cannot use it, for example because the account is not on credit billing.
8. If the API key is missing, tell the user to set the `CARSXE_API_KEY` environment variable (see AGENTS.md).
