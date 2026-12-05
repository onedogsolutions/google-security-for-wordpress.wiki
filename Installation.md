# Installation

## Requirements

- WordPress 5.8 or higher, PHP 7.4 or higher. The plugin refuses to activate below either and tells you why.
- A Google reCAPTCHA v3 site/secret pair, **or** a reCAPTCHA Enterprise site key plus a Google Cloud project ID and API key.
- WooCommerce is optional. Form plugins are optional.

## Install

1. Download the release ZIP (or build one — see [[Development]]).
2. In WordPress: **Plugins → Add New → Upload Plugin**, choose the ZIP, **Install Now**, then **Activate**.
3. Open **Settings → Google Security**.

Via WP-CLI:

```bash
wp plugin install google-security-for-wordpress-2.33.0.zip --activate
```

## Where the settings live

Everything is on one screen, **Settings → Google Security** (`options-general.php?page=gswp-admin`), organised into five tabs:

| Tab | Contains |
|---|---|
| API Credentials | Key type, site key, secret key, GCP project ID and API key |
| Form Protection | WordPress, WooCommerce, comments, Beaver Builder, PowerPack, and the form providers |
| Enterprise Defense | Transaction Defense, Account Defender, Password Defense |
| Two-Factor Auth | Enrollment policy, enforced roles, grace period, application passwords |
| Alerts & Compatibility | Email alerts, logging, trusted proxies, CDN toggles, reCAPTCHA conflict mode |

The screen is a React app backed by the plugin's own REST endpoints; it is not the WordPress Settings API. See [[Diagnostics]] for the endpoints.

## Choose a key type

**Classic (`gswp_key_type` = `classic`)** — a reCAPTCHA v3 site key and secret key. Tokens are verified against `siteverify`. Score thresholds apply; there are no fraud or account assessments.

**Enterprise (`gswp_key_type` = `enterprise`)** — a reCAPTCHA Enterprise site key, the Google Cloud **project ID**, and a **project API key**. This is required for:

- Transaction Defense and the `transactionData` block sent on payments
- Account Defender and `userInfo` on login/registration assessments
- Google-side annotations after a successful or failed login, and after a payment
- Password Defense
- The API Diagnostics tool (which probes the Enterprise endpoints)

Two Enterprise prerequisites live in Google Cloud Console, not in the plugin: the reCAPTCHA Enterprise API must be enabled for the project, and Transaction Defense must be *activated for the site key* under **reCAPTCHA Enterprise → Fraud Defense**. The plugin can send `fraudPrevention: ENABLED` and correctly report it unactivated; it cannot turn it on.

## Turn on a surface

Every protection surface is **off by default**. Enabling one prints a token field, loads the loader, and enforces the threshold for that surface only.

| Surface | Enable option | Threshold option |
|---|---|---|
| WordPress login (`wp-login.php`) | `gswp_enable_wp_login` | `gswp_threshold_wp_login` |
| WordPress registration | `gswp_enable_wp_register` | `gswp_threshold_wp_register` |
| WordPress lost password | `gswp_enable_wp_lostpassword` | `gswp_threshold_wp_lostpassword` |
| WooCommerce login | `gswp_enable_login` | `gswp_threshold_login` |
| WooCommerce registration | `gswp_enable_registration` | `gswp_threshold_registration` |
| WooCommerce checkout | `gswp_enable_checkout` | `gswp_threshold_checkout` |
| Native comments | `gswp_enable_comments` | `gswp_threshold_comments` |
| Beaver Builder contact / subscribe | `gswp_enable_bb_contact`, `gswp_enable_bb_subscribe` | `gswp_threshold_bb_contact`, `gswp_threshold_bb_subscribe` |
| PowerPack contact / subscribe | `gswp_enable_pp_contact`, `gswp_enable_pp_subscribe` | `gswp_threshold_pp_contact`, `gswp_threshold_pp_subscribe` |

Form providers each have their own toggle, thresholds and internal-form list — see [[Form Providers]].

## Thresholds

Thresholds run from `0` to `1` and mean "a score at or above this is admitted". The default for every bot-scored surface is `0.5`; Transaction Defense defaults to `0.8`.

- **Raising** a threshold blocks more.
- **Lowering** it admits more.
- A payment that carries `transactionData` can be admitted *below* its threshold when Google's fraud verdict clears it — the fraud model outranks the bot score. See [[Protection Model]].

## A safe rollout order

The plugin has no dry-run or log-only mode. Its only observational posture is leaving a surface switched off, so roll out in this order:

1. **Staging first.** Configure the key, then run **API Diagnostics** so a bad key or disabled API is found before a user is.
2. **Enable one low-risk surface** (comments or a contact form) and watch the log tail and the coverage report.
3. **Enable the login surfaces**, then test a real login and a real password reset. Admin-initiated password resets from `wp-admin` are deliberately exempt and are expected *not* to carry a token.
4. **Enable checkout last**, on a store where you can place a test order.
5. **Then** consider Enterprise Defense and the form providers, and only after reading [[Release Status]] for what is verified.

## Rollback

- Turning a surface off stops printing its token field and stops enforcement on the next request. Nothing is migrated, so nothing has to be migrated back.
- Deactivating the plugin leaves its options in place. There is no uninstall routine that deletes settings or user 2FA enrollment.
- If a surface starts refusing legitimate submissions, lower its threshold first; it is the single fastest lever and needs no code change.
