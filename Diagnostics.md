# Diagnostics

Three things tell you what the plugin is actually doing: **API Diagnostics**, the **coverage report**, and the **log**.

## API Diagnostics

The **Enterprise Defense** tab's diagnostics button runs a live probe and returns six sections:

| Section | What it answers |
|---|---|
| `configuration` | Is the key type complete for what is switched on? Are project ID, API key and site key present? Is password defense supported by this server? |
| `connectivity` | Does a real request to Google succeed? Enterprise keys use a test assessment with a dummy token (`expectedAction: diagnostic`); classic keys use `siteverify` |
| `account_defender` | The **exact `userInfo` payload** the plugin sends, with the salted `accountId`, `createAccountTime` and the email only when sharing is on |
| `transaction_defense` | The **exact `transactionData` payload** the plugin sends, and whether `fraudPrevention` is echoed as `ENABLED` |
| `loader_conflicts` | Other reCAPTCHA loaders and keys this plugin found |
| `form_coverage` | The per-form coverage report across all active providers |

The payload sections exist so an operator can audit what leaves the site. Secret values are masked in the output; tokens are dummy values.

Two readings matter most:

- **`fraudPrevention` echoed is not fraud defense activated.** It confirms the field travelled. Activation happens in Google Cloud Console.
- **A configuration `ok` with a connectivity failure** almost always means the API is not enabled for the project, the API key is restricted to a different API, or the site key belongs to a different project.

## Coverage report

The form coverage section is the guard against silent gaps. A form plugin's own reCAPTCHA covers all of its forms automatically; this plugin covers only what it hooks, so the report states plainly which forms it would protect if the plugin's own implementation were retired.

Per form: `eligible`, `covered`, `payment`, `account`, `native`, `enforcement`, `injected`, `internal`, and where supported `action`, `context`, `account_feed`, `password`, `last_rejection`, plus provider-specific notes. Eligible-but-uncovered forms are listed separately from deliberately ineligible ones.

## Logging

`GSWP_Log` writes every event to three sinks, because each one failed on its own once:

1. **WooCommerce's logger** when WooCommerce is available, preserving the familiar `gswp` log source.
2. **The PHP error log**, unconditionally for warnings and errors — not only under `WP_DEBUG`. A security event is worth a line in the server log on a site that has no log viewer.
3. **A short database tail** (`gswp_log_tail`, 50 entries) so the settings screen can show recent events on a site with no log viewer at all.

This exists because every call used to go to `wc_get_logger()`, which does not exist without WooCommerce. On a site taking payments through Gravity Forms and no WooCommerce, the loudest message in the plugin — "this form is being submitted unscored" — was written nowhere.

`gswp_verbose_logging` adds per-assessment detail, including every Transaction Defense risk value. Leave it off in normal operation; turn it on while diagnosing.

## Email alerts

Alerts are for the events an administrator should hear about without opening the dashboard: a suspicious login on an administrator-capable account, a suspicious registration, a suspicious lost-password request, a flagged checkout, and a leaked credential.

| Option | Default | Meaning |
|---|---|---|
| `gswp_alerts` | `0` | Master switch |
| `gswp_alert_email` | empty | Comma-separated recipients; falls back to the site admin email |
| `gswp_alert_mode` | `immediate` | `immediate`, `hourly` or `daily` digest |
| `gswp_alert_login`, `gswp_alert_registration`, `gswp_alert_checkout`, `gswp_alert_leak` | `1` | Per-event switches |

Two brakes keep an alert storm from becoming the incident:

- **Per-event dedupe.** A transient keyed to the event suppresses repeats — six hours by default for login, one hour for other events. Filter: `gswp_alert_dedupe_window`.
- **Hourly circuit breaker.** At most five immediate emails per rolling hour; beyond that, events queue and flush as one digest. Filter: `gswp_alert_hourly_cap`.

Events that cannot be delivered are counted rather than silently dropped, and the queue has a hard cap so a burst cannot bloat the options table.

## REST endpoints

All endpoints are under `gswp/v1`, require `manage_options`, and are called by the settings app:

| Endpoint | Method | Purpose |
|---|---|---|
| `/settings` | `GET` | The full settings payload plus derived state (`pd_supported`, coverage data, provider map) |
| `/settings` | `POST` | Save settings; thresholds and internal-form lists are validated against an allow-list |
| `/diagnose` | `POST` | The six-section diagnostic above |
| `/refresh-cdn-ips` | `POST` | Refresh Cloudflare or QUIC.cloud ranges on demand |

The MainWP child bridge calls the same read/update logic directly, after MainWP authenticates the dashboard, so the two surfaces cannot drift.

## Reading a rejection

| Symptom | Likely cause |
|---|---|
| "Anti-spam verification token is missing" | No token field on the page, or a form that reset itself after the token was spent. Check `injected` in the coverage report |
| A refusal on a form you expect to be spam-filed | The form was classified as account-creating or payment. Check `enforcement` and `account` in the coverage report |
| Every submission scored low on a proxied site | The proxy is not declared trusted, so Google sees the edge IP. Configure trusted proxies |
| A checkout blocked with a good bot score | Transaction Defense flagged it, not the score. Look for `gswp_checkout_blocked` and the order note |
| Coverage gap warning in the log | An eligible form could not be bound; the form is submitted unscored. Treat this as a defect report, not a setting |
