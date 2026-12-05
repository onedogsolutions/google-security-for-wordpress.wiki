# Two-Factor Authentication

TOTP two-factor authentication compatible with Google Authenticator, Authy and any RFC 6238 app. It is a second factor on **interactive** logins only — it is not a replacement for a strong password, and it does not protect logins that cannot answer a challenge (see below).

## The flow

1. The user submits a correct username and password.
2. If the user is enrolled, `enforce_second_factor()` clears the freshly issued auth cookie, stores a **single-use pending token** in a cookie, and returns a `gswp_2fa_required` state — no session is established yet.
3. A code popup appears on the login screen (a modal, so it works on `wp-login.php` and on themes that restyle it).
4. The submitted code is verified against the user's TOTP secret or a backup code, and only then is the auth cookie reissued.

The pending token is what authorises completion: a code cannot be submitted without a password check that already succeeded in the same browser.

## Enrollment

Users enrol from **Users → Profile → Two-Factor Authentication**: scan the QR code or enter the setup key, confirm a 6-digit code, then save the backup codes shown once.

The feature's master switch (`gswp_tfa_enabled`, default on) makes enrollment *available*. Enforcement is a separate decision, made per role.

## Enforcement

| Option | Default | Meaning |
|---|---|---|
| `gswp_tfa_enforced_roles` | empty | Roles that must enrol. Empty means nobody is forced |
| `gswp_tfa_grace_days` | `14` | Days a newly enforced user may keep working before the admin is locked. `0` means no grace at all |

A user in an enforced role who has not enrolled is redirected to their profile page (with `gswp_2fa_required=1`) on any other admin screen. The grace clock starts on their **first** admin visit while unenrolled, so a user hired months after rollout gets the same full window as everyone else — not an already-expired one.

## Remembered browsers

With `gswp_tfa_remember` on (default), a user can tick **Remember this browser for 30 days**. Trusted browsers are stored per user with a bounded list, and the whole list is revoked when the password changes, so a stolen browser token does not survive a reset.

A trusted browser is **not** trusted when Account Defender has flagged the login: a forced step-up always requires the code. A remembered browser that skips a step-up Google explicitly asked for would defeat the point of both features.

## Secrets are bound to the site

With `gswp_tfa_env_binding` on (default), an enrolled secret records the origin (host) it was enrolled on. If the database is copied to another host — a staging clone, a migration, a restore onto a different domain — the secret is **foreign** there, and the user is treated as unenrolled on the new site rather than being handed a code prompt they cannot satisfy.

A foreign secret also grants one fresh grace window on the new site, reset once per detected origin change, so a site move does not instantly lock every enforced user out of their own admin. The clock does not keep resetting on a persistent mismatch, because that would let an enforced user stay unenrolled indefinitely.

Filter `gswp_2fa_site_origin` overrides how the origin is computed.

## Backup codes

- Ten codes, generated at enrollment, **hashed at rest**, single-use.
- Shown exactly once. The profile screen reports how many remain and can generate a new set (which invalidates the old set).
- An administrator can regenerate codes for a user who has lost both their authenticator and their codes; that is the recovery path, and it is deliberately an administrator action.

## Logins that cannot answer a challenge

| Login path | Behaviour for an enrolled user |
|---|---|
| Browser (`wp-login.php`, WooCommerce, PowerPack, theme login forms) | Challenge required |
| XML-RPC password login | **Refused.** A programmatic client cannot answer a TOTP prompt, and permitting it would be a bypass of the second factor |
| Cron | Left alone. It is the site authenticating itself, not a person |
| REST requests carrying a valid authentication cookie or nonce | Left alone |
| Application passwords (REST or XML-RPC) | Governed by the application-password block below |

### Application passwords

`gswp_tfa_block_app_passwords` refuses application-password authentication for enrolled users with `application_passwords_disabled_for_user`. `gswp_tfa_app_password_exempt_users` lists user logins exempt from that block — the right place for the service account that a monitoring or management tool connects as.

An application password is a long-lived credential that bypasses the second factor entirely, which is why blocking it for enrolled users is offered at all. It is off by default because turning it on can break integrations that were working.

## Interplay with the rest of the plugin

- **Account Defender** can force a step-up on `SUSPICIOUS_LOGIN_ACTIVITY`, and two-factor outcomes are annotated back to Google with the same assessment as the login.
- **Password Defense** refuses a known-leaked password *before* the second factor is reached; the ordering is deliberate, because a leaked password should be changed, not confirmed with a code.
- **Login scoring** runs on the password submission; the two-factor step does not re-score, it completes the login the verifier already assessed.

## Rolling it out

1. Leave enforcement empty. Announce that 2FA is available and ask administrators and editors to enrol voluntarily.
2. Confirm enrollment works for at least one account, including a backup-code login.
3. Set a generous grace period (14 days is the default) and enforce the roles you actually need — administrators first.
4. Decide on application passwords: list the integrations and service accounts that need an exemption *before* turning the block on.
5. Re-issue backup codes for anyone whose codes predate a restore or migration.
