# Google Security for WordPress

A Google-powered security suite for WordPress by [One Dog Solutions](https://onedog.solutions/): reCAPTCHA scoring on the WordPress and WooCommerce forms that bots actually attack, TOTP two-factor authentication compatible with Google Authenticator, and — with a reCAPTCHA Enterprise key — Google's transactional fraud and account-takeover signals. It works with or without WooCommerce.

## What the plugin does

- **Scores form submissions with Google reCAPTCHA.** Classic v3 keys use the `siteverify` endpoint; Enterprise keys use the assessments API. Each protected surface has its own on/off switch and its own score threshold.
- **Protects the forms that matter.** `wp-login.php`, WordPress registration and lost password, native comments, WooCommerce login/registration/checkout (including the Blocks/Store API checkout), Beaver Builder and PowerPack login and subscribe modules, the Xootix login/signup popup, and — through dedicated providers — Gravity Forms, Fluent Forms, Contact Form 7 and WS Form.
- **Files spam instead of refusing it where the host plugin allows it.** On a form provider, a low score is handed to the host's own spam channel when the form is not security-sensitive, so a legitimate-looking customer is not shown a dead end.
- **Scores payments before they are charged.** On Stripe-backed payment forms the assessment runs before a PaymentIntent exists, and a captured payment is always admitted.
- **Adds TOTP two-factor authentication.** Google Authenticator/Authy, backup codes, role-based enforcement, remembered devices, site-bound secrets, and an optional block on application passwords for enrolled users.
- **Adds Enterprise fraud signals.** Transaction Defense (payment fraud), Account Defender (takeover and fake-signup detection), and Password Defense (breached-credential checks that never send the password to Google).
- **Reports rather than hides conflicts.** It never removes another plugin's reCAPTCHA hooks; it discovers the other plugin's stored key and tells the operator, who decides.

## Requirements

| Requirement | Detail |
|---|---|
| WordPress | 5.8 or higher |
| PHP | 7.4 or higher (8.1+ recommended) |
| Google keys | A reCAPTCHA v3 site/secret pair, **or** a reCAPTCHA Enterprise site key with a Google Cloud project ID and API key |
| Optional | WooCommerce, or any supported form plugin. The plugin does not require WooCommerce. |

## Current release

`main` is at **v2.33.0** (Phase 65), which adds a WS Form provider — the fifth — at parity with Gravity Forms, Fluent Forms and Contact Form 7. It ships **held back**: an upgrade changes nothing until an operator enables it.

The provider was exercised on a staging site through the real WS Form PRO submission pipeline with Google's and Stripe's HTTP responses stubbed (77/77), but no browser, real Google score, or real Stripe charge has been observed. The [Release Status](https://github.com/onedogsolutions/google-security-for-wordpress/wiki/Release-Status) page states exactly what is and is not verified.

## Wiki pages

- [[Installation]] — install, key types, thresholds, and a safe rollout order.
- [[Protection Model]] — how a token is minted, verified, cached and enforced, and what happens when things fail.
- [[Form Providers]] — Gravity Forms, Fluent Forms, Contact Form 7 and WS Form: what each one classifies and where it files spam.
- [[Enterprise Defense]] — Transaction Defense, Account Defender and Password Defense.
- [[Two-Factor Authentication]] — enrollment, enforcement, recovery and application passwords.
- [[Compatibility]] — MainWP, WooCommerce Blocks, page builders, Xootix, and reCAPTCHA coexistence.
- [[Diagnostics]] — the API Diagnostics tool, logging sinks, alerts, and the REST endpoints.
- [[Release Status]] — what v2.33.0 shipped with, what is verified, and what is still outstanding.
- [[Development]] — build, lint, version sync, packaging, and the manual test harnesses.

## Source of truth

- [Repository README](https://github.com/onedogsolutions/google-security-for-wordpress/blob/main/readme.txt)
- [Core project state](https://github.com/onedogsolutions/google-security-for-wordpress/blob/main/STATE.md) — the full phase-by-phase record, including evidence and open items.
- [Manual test harnesses](https://github.com/onedogsolutions/google-security-for-wordpress/tree/main/tests/manual) — in-WordPress verification scripts, run on staging.

## License

GPLv2 or later.

---

*Updated: 2026-12-04 for v2.33.0.*
