# Protection Model

This page describes what the plugin does between a visitor's click and a verdict, and — more usefully — what it deliberately does *not* do when something goes wrong.

## 1. The token lifecycle

**The render gate and the enforcement gate are the same predicate.** `GSWP_Recaptcha_Loader::will_load()` reads only stored options: is a site key configured, and is this surface switched on. The same predicate decides whether a token field is printed and whether `verify_token()` runs for that context. Two consequences are intentional:

- Enforcement can never outlive the field. Turning a surface off removes both halves in the same request.
- A caller cannot opt out by omitting a field. Deciding from the request body would let a submission skip verification simply by not posting `g-recaptcha-response`.

**One owner of the Google script.** The plugin is the only thing that enqueues `grecaptcha` for its own forms, and it coordinates with loaders other plugins enqueued (see [[Compatibility]]).

**The bootstrap mints, refreshes and re-mints.** The inline bootstrap populates every `.g-recaptcha-response` field on load, on an interval, and through a `MutationObserver` for fields that appear later. Each minted field is stamped with `data-gswp-minted`, and a token older than `MAX_TOKEN_AGE` is considered stale.

On checkout and on Contact Form 7 — both of which serialize their payload synchronously, leaving no room for an async refresh to land — a submit carrying a stale token is **vetoed in the capture phase**, a fresh token is minted, and the form is resubmitted. Failure degrades to sending the stale token to the server; it never leaves a visitor staring at a spinner. Veto suppression is keyed to *failure*, not to every veto, so the recovery path keeps working.

Every form the plugin fills also re-mints after its own success or reset event, so the next submission does not reuse a spent token.

## 2. Verification

`GSWP_Verifier::verify_token( $context, $expected_action, $event_extra, $account_identifier, $token )` is the single entry point.

1. **Reset per-request state** — the last score, token action, assessment name and fraud/account verdicts.
2. **Attach `userInfo`** on login and registration assessments so Account Defender can build a site-specific model of the account.
3. **Skip when there is nothing to verify** — if no site key is configured, or the configured key type is incomplete, verification passes and logs why. This is fail-open by design: a half-configured plugin must never lock a site out.
4. **Reject a missing token** with `recaptcha_missing` and a "refresh and try again" message.
5. **Reuse a verdict for the same token on the same request.** reCAPTCHA tokens are single-use, so a second verification of the same token would come back `DUPE`. The cache key is `token | context | expected action` — not the token alone — because the cached verdict was computed against a specific context's threshold and action check. A verdict earned under a permissive context must not satisfy a stricter one in the same request.
6. **Call Google.** Classic keys go to `siteverify`; Enterprise keys create an assessment with `expectedAction` and any `event` extras (`transactionData` for payments, `userInfo` for accounts).
7. **Check the token's own action** (Enterprise) against the expected action. A list of accepted actions is only ever used to also accept a second action name the plugin itself minted — never to widen what a caller may claim.
8. **Apply the threshold** `gswp_threshold_{$context}`.

### The fraud verdict outranks the bot score

A payment assessment that carried `transactionData` has already been judged by the model built to judge payments. When that verdict clears the transaction, a low bot score is admitted. This exists because a paying customer was told he looked like spam on a checkout Google's own fraud model had already approved.

Refusal ordering is fixed: a low score that the fraud model did not clear is refused as `recaptcha_low_score` **before** the Transaction Defense block runs; `gswp_checkout_blocked` fires for a payment the score admitted but the fraud model flagged.

## 3. What happens on each surface

| Surface | Low score | Notes |
|---|---|---|
| WordPress login, registration, lost password | Refused with a message | Lost password is the most-attacked form on a typical site; it is scored on every submission |
| WooCommerce login, registration | Refused with a message | |
| WooCommerce checkout (classic and Blocks/Store API) | Refused before the order is placed | Fraud-cleared payments admitted; see above |
| Comments | Refused with a message | |
| Form providers | Filed as host-plugin spam where the host supports it, otherwise refused | Provider-by-provider detail on [[Form Providers]] |
| Provider payment forms | Refused **before** a PaymentIntent is created; a captured payment is always admitted on the second pass | |

Two rules apply to every payment path:

- **Score before charge.** The assessment happens before the payment object exists, so a refusal costs no authorisation attempt.
- **A captured payment is never stranded.** If a payment has already been captured, the success pass admits it even when the binding to the original verdict is missing or expired — admitting with a warning beats refusing a charge that already happened.

**A spent token is not a spam signal.** Each payment-capable provider writes a companion field naming the token the click spent. A re-post carrying a token that already has a verdict replays that verdict instead of scoring a second time, so a legitimate retry is not punished for being a retry.

## 4. Deliberate exemptions

| Case | Behaviour | Why |
|---|---|---|
| Admin-initiated password resets (`users.php` row action, bulk action, profile "Send Reset Link") | Exempt, after re-proving capability and nonce | None of the three entry points can deliver a token: an `<a href>`, a `GET` form where the verifier reads `POST`, and an AJAX action whose wire name is hyphenated. Four releases tried and failed; exemption is the honest answer |
| Forms marked internal | Not scored, listed in the coverage report | An operator's own admin-side form should not be judged by a bot score |
| Coverage gap — an eligible form the provider cannot bind | Not scored; `gswp_form_coverage_gap` fires and a warning is logged | A form that is submitted unscored should say so out loud rather than fail closed on every submission |
| WS Form "Save & Continue" partial saves | Never scored, never blocked | A partial save cannot be refused without destroying the feature |

## 5. The client IP

Every assessment carries `userIpAddress`, and Google weighs it. `GSWP_Client_IP` resolves it:

- `REMOTE_ADDR` is the default, because it is the only value in the request an attacker cannot choose.
- A forwarding header (`X-Forwarded-For`, `CF-Connecting-IP`, `True-Client-IP`, `X-Real-IP`) is read **only when `REMOTE_ADDR` is itself a declared trusted proxy**.
- A forwarded chain is walked **from the right** — the end each hop appends to — skipping trusted hops until an address appears that no trusted proxy vouched for.
- The trusted list is empty by default, so upgrading changes nothing until proxies are declared. Cloudflare and QUIC.cloud can be trusted with one click each; their published ranges are fetched from the provider, refreshed daily by cron, and merged with the manual list.
- A "behind a proxy but unconfigured" warning is sent once, not on every request.

Filters: `gswp_trusted_proxies`, `gswp_client_ip`.

## 6. Hooks and filters

Actions:

- `gswp_checkout_blocked` — a payment the score admitted but the fraud model flagged.
- `gswp_form_coverage_gap` — an eligible form was submitted unscored.
- `gswp_leaked_credentials` — Password Defense found a breached credential.

Filters most relevant here:

| Filter | Purpose |
|---|---|
| `gswp_defer_score_to_fraud_verdict` | Override the "fraud verdict outranks the score" rule |
| `gswp_trusted_proxies`, `gswp_client_ip` | Client IP resolution |
| `gswp_provider_migrates_by_default` | Whether a provider may auto-enable on upgrade |
| `gswp_*_form_is_internal` | Per-provider internal-form exemptions |
| `gswp_*_low_score_as_spam` | Per-provider spam-filing policy |

The full per-provider list is on [[Form Providers]].

## 7. What this model refuses to do

- **It does not remove another plugin's reCAPTCHA hooks.** It reports the conflict and lets the operator retire the other key at its source.
- **It does not take over another plugin's settings.** An earlier release wrote into Gravity Forms' own settings and corrupted them; that behaviour is gone and replaced by detection and a warning.
- **It does not silently resolve divergent site keys.** Two Enterprise keys cannot both be pre-rendered on one page, so the plugin says so instead of guessing.
- **It does not guess a binding it could not read from source.** Where a host plugin's structure could not be inspected, the integration says so in its coverage report rather than shipping a plausible-looking mapping.
