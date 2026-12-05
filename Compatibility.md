# Compatibility

The plugin is designed to sit in a site that already has other security and form software. This page is about the seams.

## Integrations at a glance

| Integration | What the plugin adds | Options used |
|---|---|---|
| WooCommerce (classic checkout) | Token field on the shortcode checkout, scored on `woocommerce_after_checkout_validation` | `gswp_enable_checkout`, `gswp_threshold_checkout` |
| WooCommerce Blocks / Store API | A Store API extension (`extensions.gswp.token`) scored on the Store API checkout hook | Same as classic |
| WooCommerce login / registration | Scored like the WordPress forms | `gswp_enable_login`, `gswp_enable_registration` |
| Native comments | Token field on the comment form | `gswp_enable_comments` |
| Beaver Builder core modules | Login, contact and subscribe modules | `gswp_enable_wp_login`, `gswp_enable_bb_contact`, `gswp_enable_bb_subscribe` |
| PowerPack for Beaver Builder | Login, contact and subscribe modules | `gswp_enable_wp_login`, `gswp_enable_pp_contact`, `gswp_enable_pp_subscribe` |
| Login/Signup Popup (Xootix) | Token scoring on its AJAX login, registration and lost-password forms | Reuses the WordPress form toggles and thresholds |
| Gravity Forms, Fluent Forms, Contact Form 7, WS Form | Full providers — see [[Form Providers]] | `gswp_provider_*_enabled` |
| MainWP | Dashboard-side settings read/write over MainWP's signed channel | — |

## WooCommerce Blocks and the Store API

The classic checkout renders a server-side form, so a hidden field can be injected and a normal `$_POST` submission scored. The Checkout block does neither: it submits over the Store API, and the classic validation hooks never fire. A store on the block checkout would otherwise receive **zero** scoring and zero Transaction Defense.

The plugin therefore: registers a frontend integration that puts a fresh token in `extensions.gswp.token`, scores that token on the Store API checkout hook, and writes the assessment name to order meta so the order-based annotation layer still fires. The behaviour a customer sees is the same as the classic checkout, and so is the failure message.

## Beaver Builder and PowerPack

Both builders' login modules reuse the **WordPress login** toggle and threshold, because they authenticate through WordPress core. Their contact and subscribe modules have their own toggles, because they are ordinary form submissions with no account to protect.

## Login/Signup Popup (Xootix)

The popup exposes clean validation filters that run before authentication, so no request sniffing is needed. One detail is worth knowing because it has already caused a shipped defect:

- Token **injection** is keyed on the form's *render slug* — the argument the template action passes inside the `<form>` (for lost password: `lostpw`).
- **Validation** is keyed on the popup's own validation filters, which dispatch on the plugin's wire action (`lostPassword`).

These are different identifiers. Keying injection off the wire action is how the lost-password form shipped with no token field at all through v2.30.0, so every popup reset failed with "Anti-spam verification token is missing". The second-stage forms (`resetpw`, `single`) are exempt from token injection: they are protected by their own nonce and flow.

## reCAPTCHA coexistence

Sites commonly end up with two reCAPTCHA stacks: this plugin's, and the one shipped by a form plugin.

**The plugin never removes another plugin's hooks or settings.** It does three things instead:

1. **Owns its own loader.** `GSWP_Recaptcha_Loader` is the single place this plugin enqueues `grecaptcha`.
2. **Deduplicates what it can see.** The conflict guard filters `script_loader_tag`:
   - `off` (default) — share loaders that use the same key, report the ones that differ, remove nothing.
   - `active` — identical to `off` since 2.18.1; kept as a distinct stored value for compatibility.
   - `site` — the only mode that removes anything: suppresses divergent-key loaders on every front-end page. Destructive by design, opt-in only, and it may stop the other plugin's forms from working.

   **Limit of the mechanism:** it only sees loaders WordPress enqueued. WS Form appends its reCAPTCHA tag with jQuery at runtime, so `site` mode cannot suppress it. Coexistence with WS Form rests instead on WS Form's own guard — when this plugin's loader has already defined `grecaptcha`, WS Form reuses it.
3. **Discovers the other key and says so.** `GSWP_Foreign_Recaptcha` scans options whose names suggest captcha configuration, looks for values shaped like a Google site key, and reports what it found under the option name it found it in. Known options get a friendly plugin label; unknown ones are reported verbatim rather than skipped. Forms' own captcha state is reported per form in the coverage audit.

A divergent site key observed **on a real front-end page** raises an admin notice through `GSWP_Loader_Notices`, so the operator learns about it from the site rather than from a log nobody reads.

### Why it will not switch the other plugin off

An earlier release filtered a host plugin's stored settings so its reCAPTCHA would stand down, on the grounds that a read filter is reversible and writes nothing. It is not: a settings screen reads its option to populate its fields and saves back what it read, so the filtered value round-trips to disk the first time anyone opens that screen. That is exactly what emptied Gravity Forms' reCAPTCHA keys in 2.20.4. Detection stayed; enforcement went.

## MainWP

The child-side bridge answers the **MainWP for Google Security for WordPress** dashboard extension. Requests only arrive through MainWP Child's `mainwp_child_extra_execution` filter with the `mwpgswp` action key, strictly after MainWP Child has authenticated the dashboard with its RSA signature, and they run as the connected admin user. When MainWP Child is absent the filter never fires, so the bridge is inert.

Because the bridge routes through the same REST callbacks the settings screen uses, new settings flow to MainWP without per-setting work: provider toggles travel in a generic `provider_enabled` map keyed by provider id. Only per-provider *thresholds* are added one by one.

## Trusted proxies and CDNs

Covered in [[Protection Model]], but the compatibility point belongs here: on a site behind a proxy, every visitor is reported to Google from the proxy's address unless the proxy is declared trusted. That depresses everyone's score and teaches Account Defender that the whole site shares one network.

The plugin offers one-click trust for Cloudflare and QUIC.cloud — ranges fetched from the provider, refreshed daily, merged with any manual list — and leaves the manual header choice to the operator. Default is an empty list, which means "keep behaving exactly as before".

## Client IP related filters

| Filter | Purpose |
|---|---|
| `gswp_trusted_proxies` | Override or extend the trusted proxy list |
| `gswp_client_ip` | Override the resolved client IP entirely |
