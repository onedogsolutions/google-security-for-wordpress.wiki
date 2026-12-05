# Form Providers

A form provider is how the plugin protects a third-party form builder's submissions. Each provider ships as a class implementing `GSWP_Form_Provider`, is registered once by `GSWP_Form_Provider_Registry`, and is gated on its own option.

Four providers ship today: **Gravity Forms**, **Fluent Forms**, **Contact Form 7** and **WS Form**.

## What a provider does

- Injects a token field into every *eligible* form it can bind to.
- Scores the submission server-side, in the host plugin's own validation pipeline.
- **Classifies** the form, because the same builder can produce a contact form, a registration form, a password reset or a payment. Classification decides which action the token is minted for and which threshold applies.
- Files a low score through the host's **own spam channel** where one exists, instead of showing a customer a dead end. Security-sensitive forms still refuse outright.
- On payment forms, scores **before** a payment object is created and always admits a captured payment on the second pass.
- Reports a **coverage audit**: per form, whether it is eligible, covered, a payment form, an account form, and what it last rejected.

Providers never remove the host plugin's reCAPTCHA hooks and never write into the host plugin's settings. The host's native captcha state is *reported* so an operator can retire it at the source.

## Provider status

| Provider | Id | Enable option | Auto-enabled on upgrade | Status |
|---|---|---|---|---|
| Gravity Forms | `gravity-forms` | `gswp_provider_gravity_forms_enabled` | **Yes** | Longest-running provider; most field evidence |
| Fluent Forms | `fluent-forms` | `gswp_provider_fluent_forms_enabled` | No — held back since 2.23.0 | Verified on a live install for token transport, payment lifecycle, rejection visibility and captcha eligibility; one account binding still open |
| Contact Form 7 | `contact-form-7` | `gswp_provider_contact_form_7_enabled` | No — held back since 2.32.0 | First release; server-side behaviour verified on staging, no browser check of the veto/re-mint timing |
| WS Form | `ws-form` | `gswp_provider_ws_form_enabled` | No — held back since 2.33.0 | First release; driven through WS Form's real submit pipeline on staging with Google and Stripe stubbed |

A provider is held back by existing in the registry's holdback list, so an upgrade changes nothing until an operator deliberately turns it on. The rule is stated in the code: a first-release provider's bindings are necessarily less verified, and the failure mode of one wrong binding is every payment and account form on the site failing closed.

There is also a global kill switch: `gswp_form_providers_enabled` (default `1`) and the constant `GSWP_DISABLE_FORM_PROVIDERS`. Either one off disables every provider at once, and `is_on()` returns false whenever the global switch is off, so the admin UI and runtime can never disagree.

## Thresholds

| Provider | Options |
|---|---|
| Gravity Forms | `gswp_threshold_gf_submit`, `_gf_register`, `_gf_account_update`, `_gf_password` |
| Fluent Forms | `gswp_threshold_ff_submit`, `_ff_register`, `_ff_account_update`, `_ff_password` |
| Contact Form 7 | `gswp_threshold_cf7_submit` (all CF7 submissions share this threshold) |
| WS Form | `gswp_threshold_wsf_submit`, `_wsf_register`, `_wsf_account_update`, `_wsf_password` |

The context a form resolves to is visible in the coverage report, per form.

## Rejection versus spam filing

| Form kind | Low score |
|---|---|
| Contact / generic submission | Filed as spam where the host supports it (`gswp_*_low_score_as_spam` can force either policy) |
| Registration / account update / password reset | Refused |
| Payment | Refused before the payment object exists |

Spam filing is only used where the host can accept it silently. On Fluent Forms and Contact Form 7 the submission is marked through the plugin's native spam/refusal channel; on Gravity Forms and WS Form the score is passed to the host's own spam level. A strict refusal leaves a visible error rather than pretending to succeed, because a refusal on an account-creating form must not look like a successful signup.

## Coverage report

The audit is reporting, not a gate. Per form it exposes:

`id`, `title`, `eligible`, `covered`, `payment`, `account`, `native` (host captcha state), `enforcement` (`reject` or `allow`), `injected` (whether a token field was observed on a real render), `internal`, and — where the provider supports them — `action`, `context`, `account_feed`, `password`, `last_rejection`, plus provider-specific notes.

Verified forms that are eligible but not covered are listed as `uncovered`; forms that are deliberately excluded (native v2 challenge, internal form) are listed as `ineligible`. The two lists are deliberately separate: one is a gap to fix, the other is a decision already made.

Three signals are worth watching in the report:

- `injected: false` on a form you expect to be covered — the token field never reached the page.
- `enforcement: allow` on a form that creates accounts — classification did not recognise it.
- `account_feed` empty on an account form — the bindings could not be read, and account classification is therefore a filter-only decision.

## Internal forms

Each provider has a list of form ids that are never scored, for operator-side forms (an admin-only discount request, a quote builder, a test form):

| Provider | Option |
|---|---|
| Gravity Forms | `gswp_gf_internal_forms` |
| Fluent Forms | `gswp_ff_internal_forms` |
| Contact Form 7 | `gswp_cf7_internal_forms` |
| WS Form | `gswp_wsf_internal_forms` |

Internal forms appear in the coverage report with `internal: true`. Marking a form internal is a deliberate exclusion, not a coverage gap.

## Provider-specific notes

### Gravity Forms

- Bindings were read from installed Gravity Forms source rather than documentation, after a phase in which documentation-derived bindings produced a defect.
- Payment classification covers the Stripe and PayPal add-ons. The Stripe Payment Element runs a **pre-check** assessment; if the pre-check fails, Gravity Forms' native re-post is made to replay that refusal rather than score a fresh token a second time. A companion field names the token a click spent.
- A native v2 Gravity Forms challenge makes the form ineligible; a v3 or Enterprise field is eligible, because superseding it is the point.
- An account-classification defect here once told a real customer she was spam while editing her own profile. That incident is why "classify account forms correctly" is treated as a payment-grade requirement.

### Fluent Forms

- Classifies account create versus account update from the plugin's own Pro feed rows, not from a form title or a guessed meta key.
- Payment lifecycle and account binding are covered by the manual harnesses `tests/manual/20`–`28`.
- Held back because its bindings were written before the discovery suite had been run against a live install.

### Contact Form 7

- Reports `subscribers_only`, `demo_mode` and the native reCAPTCHA state per form, because those change what a CF7 form actually is.
- Two-pass gate on CF7's built-in Stripe service.
- The bootstrap vetoes a CF7 submit carrying a stale token and re-mints after `wpcf7reset`, since CF7 serialises its `FormData` synchronously.

### WS Form

WS Form is the least conventional host and the provider documents why:

- **A payment form is classified from its Stripe card field, not an action row.** A `stripe-elements-basic` form may store no `stripeelements` action at all — the add-on appends the action at post time — so classifying on action rows alone would leave every WS Form payment form unscored. The provider reads field types gated on the add-on being registered, and prefers the card field over the checkout button because the amount and currency live on the card.
- **The two-pass Stripe flow reuses one submit hash.** The charge happens between the init and success passes, so the success pass always admits a captured payment. The init verdict is bound to the submit hash and the PaymentIntent id; a missing or expired binding admits with a warning rather than stranding a charge. A failed init verdict is held under the token and replayed on a re-post.
- **`transactionData.value` resolves exactly as the add-on's `get_amount()` does**, including the "posted cart total or the meta value, and anything else *is* the amount" rule. Reporting a different number to Google than Stripe charges was treated as a defect, not a rounding concern.
- **Save & Continue is never scored and never blocked.**
- **Groups, sections and fields are cached in three form-agnostic statics** keyed on a `false` sentinel. The provider passes `$no_cache = true` and keeps its own per-form memo.
- **The User Management add-on could not be inspected**, so account classification is supplied through the `gswp_wsf_account_type` filter and the coverage report states `user_management_verified: false` rather than implying coverage it does not have.

## Filters

| Filter | Applies to |
|---|---|
| `gswp_provider_migrates_by_default` | Whether any provider may auto-enable on upgrade |
| `gswp_gf_form_is_internal`, `gswp_ff_form_is_internal`, `gswp_cf7_form_is_internal`, `gswp_wsf_form_is_internal` | Internal-form exclusion |
| `gswp_gf_low_score_as_spam`, `gswp_ff_low_score_as_spam` | Spam-filing policy |
| `gswp_gf_account_feed_type`, `gswp_ff_account_feed_type` | Account classification |
| `gswp_ff_txn_block_allowed` | Transaction blocking on Fluent Forms |
| `gswp_ff_error_field` | Where Fluent Forms shows a refusal |
| `gswp_cf7_audit_notes`, `gswp_cf7_billing_address` | CF7 reporting and payment context |
| `gswp_wsf_account_type`, `gswp_wsf_account_action_ids` | WS Form account classification |
| `gswp_wsf_payment_field_types`, `gswp_wsf_payment_action_ids` | WS Form payment classification |
| `gswp_wsf_billing_address`, `gswp_wsf_audit_notes` | WS Form payment context and reporting |

## Enabling a provider

1. Confirm the host plugin is active and its forms render on the front end.
2. Open the **Form Protection** tab and switch the provider on.
3. Read the coverage report. Every form you expect to be protected should be `eligible`, `covered`, and `injected`.
4. Mark operator-only forms as internal.
5. Submit a form as a logged-out visitor and confirm the rejection (or spam filing) is the one you expected.
6. On a payment form, place a test-mode order end to end. A refusal must happen *before* any authorisation attempt.
7. Watch the log tail for coverage-gap warnings.
