# Release Status

`main` is at **v2.33.0**. This page states what shipped, what was verified, and what was not. The full phase-by-phase record — including the reasoning and the failures that shaped it — lives in [STATE.md](https://github.com/onedogsolutions/google-security-for-wordpress/blob/main/STATE.md).

## Recent releases

| Version | Phase | What it changed |
|---|---|---|
| **2.33.0** | 65 | WS Form provider added — the fifth — with payment classification from the Stripe card field, spam filing through WS Form's own `spam_level`, and a two-pass Stripe gate that scores before a PaymentIntent exists |
| 2.32.0 | 64 | Contact Form 7 provider, with native spam-channel filing and a two-pass Stripe gate |
| 2.31.2 | 63 | Every payment annotation now sends a valid `TransactionEventType`. `PAYMENT` and `PAYMENT_GIVEN` were rejected by Google with HTTP 400; all three surfaces now send `PAYMENT_CAPTURE`, validated against an allow-list |
| 2.31.1 | 62 | A failed Gravity Forms Stripe pre-check is replayed on GF Stripe's native re-post instead of re-scoring a freshly minted token |
| 2.30.0 / 2.29.0 / 2.28.0 | 59 / 58 | Merged together at the operator's request: CDN proxy toggles, trusted-proxy client IP resolution, checkout token refresh, and the rule that a fraud verdict outranks a low bot score |
| 2.27.3 | 57 | Admin-initiated password resets are exempted, after four consecutive releases failed to deliver a token to any of the three admin entry points |
| 2.25.0 | 52 | PowerPack contact and subscribe form protection |

## Providers and their holdback status

| Provider | Default on upgrade | Why |
|---|---|---|
| Gravity Forms | **Enabled** | Longest-running provider; most field evidence |
| Fluent Forms | Off | Bindings predate the live discovery suite; one account binding still open |
| Contact Form 7 | Off | First release; no browser check of the veto/re-mint timing |
| WS Form | Off | First release; account classification is filter-only because the User Management add-on could not be inspected |

A held-back provider changes nothing on upgrade until an operator switches it on. See [[Form Providers]].

## v2.33.0: what is verified

- `php -l` clean on every touched PHP file; `npm run build` and `wp-scripts lint-js` clean.
- `tests/manual/36-ws-form.php` passed **77/77** on a staging site, driving **WS Form PRO 1.12.3 + Stripe Elements 1.5.8** through WS Form's real submit pipeline (`setup_from_post()` → `wsf_actions_post` → database and Stripe actions). Only Google's and Stripe's HTTP responses were stubbed.
- Covered by that run: form classification (plain, password, payment), the coverage audit, injection markup and client map, low-score spam filing with the email action skipped, missing-token and internal-exemption policy, Save & Continue neither scored nor blocked, refusal with **zero PaymentIntents created**, spent-token replay with **zero second Google calls**, init → success admission of a captured payment, `LEGITIMATE`/`PAYMENT_CAPTURE` annotation, amount parity in both `get_amount()` branches, expired-binding admission, the low-score/cleared-fraud admission rule, both refusal orderings, and native-captcha discovery.
- The published ZIP was rebuilt from the final tree, extracted, and compared: **0 SHA-256 mismatches across 44 files**; all 34 `GSWP_PLUGIN_DIR` require paths resolve inside the archive; no `.DS_Store`, `tests/`, `docs/`, `src/` or `node_modules/` content leaked in.

## v2.33.0: what is not verified

- **No logged-out front-end render check.** No one has loaded a WS Form shortcode on a real page and confirmed that the token field, spent companion, Enterprise loader and `gswp-ws-form.js` all arrive.
- **No browser has exercised the fresh-token veto and the post-submit re-mint.** The server-side decision is covered; the client-side timing is not.
- **No real Google score and no real Stripe charge.** Both were stubbed by design in the harness.
- **The User Management, PayPal Checkout, Authorize.Net, Mollie and ConvesioPay add-ons were not installed**, so those bindings were not read from source. Account classification is supplied through the `gswp_wsf_account_type` filter and the coverage report states `user_management_verified: false`.

### The checks that would settle it

1. Render a WS Form shortcode on a real page while logged out and confirm the token field, spent companion, loader and client listeners all arrive.
2. Submit a form left idle past token expiry — the veto should mint a fresh token and the submission should succeed.
3. Complete a WS Form Stripe test-mode payment end to end.
4. Submit a low-score non-payment form and confirm it lands in WS Form's spam submissions rather than a refusal.

## Standing caveats

- **Most releases in this history were not validated on a live site.** Where that is the case, the release entry says so. The evidence behind those releases is `php -l`, targeted harnesses and builds — none of which can see a wrong string in a comparison, which is how one admin-reset bug shipped four times.
- **A version probe immediately after a deploy can read old code.** With `opcache.validate_timestamps=1` and `revalidate_freq=60`, a fresh deploy is not visible for up to a minute. Call `opcache_reset()`, then probe again from a fresh request before concluding an install failed.
- **Enabling a provider mid-request leaves it unhooked.** Provider hooks are registered at boot. Flipping `gswp_provider_*_enabled` later in the same request leaves the object present but attached to nothing — a driven test then scores nothing and looks like a provider defect.
- **`readme.txt` carries no `Stable tag` and no changelog.** Release history lives here and in STATE.md.

## How this project treats verification

Three rules recur across the phase history, and they explain most of what is on this page:

1. **A binding to another codebase is verified only along the axis it was actually tested on.** "The code is present and parses" is not an axis that touches behaviour.
2. **Assert on the value that crosses the wire, not on the presence of the mechanism meant to put it there.** A test that checked for the string the code contained passed against code that could not send a password reset at all.
3. **A new provider ships held back.** Saving an operator one click is not worth shipping a binding whose failure mode is every payment form on the site failing closed.
