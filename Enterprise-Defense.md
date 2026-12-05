# Enterprise Defense

Three capabilities only work with a **reCAPTCHA Enterprise key** (`gswp_key_type` = `enterprise`, plus `gswp_gcp_project_id` and `gswp_gcp_api_key`). With a classic key they are inert, and the settings screen says so.

| Capability | What it answers | Master option |
|---|---|---|
| Transaction Defense | Is this payment fraudulent? | `gswp_txn_defense` |
| Account Defender | Is this login or signup an account takeover? | `gswp_account_defender` |
| Password Defense | Is this password already in a breach? | `gswp_password_defense` |

---

## Transaction Defense

Transaction Defense sends a `transactionData` block with the payment assessment — value, currency, billing and shipping addresses, line items, payment method — and asks Google's fraud model to score the transaction independently of the bot score.

### Two numbers, two directions

This is the part operators get wrong, so it is worth stating plainly:

- **Bot score** (`reCAPTCHA score`): `0` to `1`, higher is better. A submission is refused when the score is **below** its threshold.
- **Transaction risk** (`transactionRisk`): `0` to `1`, higher is **riskier**. A transaction is blocked when the risk **meets or exceeds** `gswp_threshold_txn` (default `0.8`).

Raising a bot threshold blocks more. Raising the risk threshold blocks less.

### Options

| Option | Default | Effect |
|---|---|---|
| `gswp_txn_defense` | `0` | Send `transactionData` and record the risk as an order note |
| `gswp_txn_block` | `0` | Actually refuse a checkout at or above the risk threshold |
| `gswp_threshold_txn` | `0.8` | The risk threshold |

Leaving blocking off is a supported posture: the assessment still runs, the risk is still recorded, and an operator can watch real risk values before turning refusals on.

### Admission policy

- A **low bot score** is admitted when the fraud verdict clears the transaction (`transactionRisk` below `gswp_threshold_txn`). The model built to judge payments outranks the generic bot score. Filter: `gswp_defer_score_to_fraud_verdict` restores the pre-2.28.0 behaviour.
- A **high risk** fires `gswp_checkout_blocked` and, when `gswp_txn_block` is on, refuses the checkout.
- Refusal ordering is fixed: `recaptcha_low_score` is evaluated before the Transaction Defense block.

### Annotations

After a payment completes, the plugin annotates the assessment — `LEGITIMATE` with `PAYMENT_CAPTURE` for a completed or processing order. Google rejects anything that is not a valid `TransactionEventType`, so the value is checked against an allow-list before it is sent; `PAYMENT_GIVEN` and `PAYMENT` are not valid types and were the cause of a run of HTTP 400 rejections.

### Coverage

Transaction Defense is wired into WooCommerce (classic and Blocks/Store API) and into all four form-provider payment paths. Each provider resolves the amount the same way its host plugin charges it, because reporting a different value to Google than Stripe charges is a defect: it teaches the model the wrong thing about every order on the site.

### What you must still do in Google Cloud

The plugin sends `fraudPrevention: "ENABLED"` and can report that it was echoed back — that is confirmation the field travelled, **not** confirmation the feature is active. Transaction Defense must be activated for the site key in **Google Cloud Console → reCAPTCHA Enterprise → Fraud Defense**. Until then the assessment carries no fraud verdict and nothing is blocked.

---

## Account Defender

Account Defender looks at the *account* dimension of a login or signup: is this a new account, a dormant one, a credential-stuffing attempt, a suspicious login location or pattern.

### What it sends

On login and registration assessments the plugin attaches `userInfo`:

- `accountId` — a salted hash of the user id (`gswp_account_salt`), never the login name or email.
- `createAccountTime` — when the account was created.
- The account email, **only** if `gswp_ad_share_email` is on. Sharing the email improves Google's model and is off by default.

### Options

| Option | Default | Effect |
|---|---|---|
| `gswp_account_defender` | `0` | Master switch |
| `gswp_ad_events` | `1` | Capture and interpret Account Defender labels on requests |
| `gswp_ad_step_up` | `0` | Force a 2FA step-up when the login is labelled `SUSPICIOUS_LOGIN_ACTIVITY` |
| `gswp_ad_block_signup` | `0` | Refuse a signup Google labels as suspicious |
| `gswp_ad_block_lostpw` | `0` | Refuse a lost-password request Google labels as suspicious |
| `gswp_ad_share_email` | `0` | Include the account email in `userInfo` |

Labels are logged, so an operator can watch what Google returns before enabling any blocking behaviour. `gswp_ad_step_up` requires two-factor authentication to be configured for the affected users; a step-up that nobody can complete is worse than no step-up.

### Annotations

Login outcomes — success, failure and two-factor outcomes — are annotated back to Google so its site-specific model keeps learning. Annotation is best-effort: a failed annotation never blocks a login.

---

## Password Defense

Password Defense implements Google's Password Check protocol natively in PHP. On a credential event the site checks the submitted username/password pair against Google's breach database **without revealing either to Google**.

### How the privacy works

- A per-request EC key **blinds** the hash of the credential pair.
- Google re-encrypts the blinded value with its own key and returns candidate breach-entry prefixes, computed over the username lookup bucket.
- The site strips its own blinding locally and compares.

Google never learns the credentials or the verdict; the site never learns anything about non-matching entries. The EC arithmetic is committed in `GSWP_EC_Cipher` and `GSWP_Scrypt`, and the implementation's constants were checked against Google's official helper used strictly as an external oracle.

### Behaviour

| Path | Behaviour |
|---|---|
| **Login** | The check is **deferred to shutdown** and runs at most once every `gswp_pd_recheck_interval` (default one week) per user. Login latency is not touched. A leak found now is enforced on the *next* login |
| **Password change / reset** | A newly chosen password that is known-leaked is refused, unless `gswp_pd_block_choice` is off |
| **Known-leaked login** | An admin notice asks the user to reset. With `gswp_pd_force_reset` on, the login is refused outright with a reset link |

### Options and filters

| Option | Default | Effect |
|---|---|---|
| `gswp_password_defense` | `0` | Master switch (also requires an Enterprise key and a supported server) |
| `gswp_pd_login` | `1` | Check logins |
| `gswp_pd_block_choice` | `1` | Refuse a leaked password at change time |
| `gswp_pd_force_reset` | `0` | Refuse a known-leaked login until the password changes |

`gswp_pd_recheck_interval` (filter) changes the per-user recheck cadence. `gswp_leaked_credentials` (action) fires when a leak is detected, for logging or notification.

### Server requirement

The EC math needs a bignum backend (GMP or bcmath). `pd_supported` in the settings payload and in API Diagnostics reports whether this server has one; when it is false the feature cannot be enabled, and says so rather than failing at the first login.

---

## Enabling Enterprise Defense

1. Configure an Enterprise key and run **API Diagnostics** ([[Diagnostics]]). It reports, per endpoint, whether the project, key and site key agree.
2. Activate Transaction Defense in Google Cloud Console if you intend to block on risk.
3. Turn on `gswp_account_defender` and `gswp_ad_events` first, with every blocking sub-option off. Watch labels and risk values in the log for a week.
4. Then enable step-up or blocking one at a time, starting with the least disruptive.
5. Place test-mode orders and confirm the recorded `transactionData` value matches the amount actually charged.
