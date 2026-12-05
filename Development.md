# Development

## Repository layout

| Path | Contents |
|---|---|
| `google-security-for-wordpress.php` | Plugin header, constants, version guards, and the bootstrap that loads every class |
| `includes/` | All PHP. One class per file, `class-gswp-*.php` |
| `src/` | React admin app (five settings tabs) — built with `@wordpress/scripts` |
| `assets/` | Front-end CSS and JS: the 2FA modal, the checkout block integration, the WS Form client |
| `build/` | Compiled admin assets. **Gitignored, but required in the release ZIP** |
| `tests/manual/` | In-WordPress verification scripts, one concern per chunk |
| `docs/plans/` | Design and audit documents, including the WS Form source audit |
| `STATE.md` | The authoritative phase-by-phase record: what shipped, what was verified, what is still open |

**Every class file is required unconditionally at bootstrap.** An earlier version loaded classes behind `is_admin()`-style conditionals and fatally failed under WP-CLI, where `is_admin()` is false and the class is still needed. If you add a class, add its `require_once` to the bootstrap list, not to a conditional.

## Build

```bash
npm install
npm run build      # production assets into build/
npm run start      # development watch
npm run lint:js
npm run lint:css
```

`build/` is not committed — it is produced by `npm run build` and copied into the release archive. A ZIP built without it installs a plugin whose admin screen never mounts.

## Versioning

The version lives in exactly four places and they move together:

1. `google-security-for-wordpress.php` — header `Version:`
2. `google-security-for-wordpress.php` — `define( 'GSWP_VERSION', ... )`
3. `package.json` — `"version"`
4. `package-lock.json` — the root entry and the top-level package entry

`readme.txt` is **not** part of that set. Since its rewrite it is a feature-oriented readme with no `Stable tag` and no changelog, and it is never version-bumped. Release history lives in STATE.md.

## Packaging a release

The archive must keep its directory shape: a flat structure produces "Failed opening required" fatals, because every include is resolved through `GSWP_PLUGIN_DIR`.

```bash
# 1. Fresh build
npm run build

# 2. Stage
mkdir -p /tmp/gswp-zip-stage/google-security-for-wordpress
cp google-security-for-wordpress.php readme.txt /tmp/gswp-zip-stage/google-security-for-wordpress/
cp -r includes assets build /tmp/gswp-zip-stage/google-security-for-wordpress/

# 3. Remove the previous archive first — zip only adds and updates, it never prunes
rm -f google-security-for-wordpress-X.Y.Z.zip

# 4. Archive
cd /tmp/gswp-zip-stage
zip -r /path/to/google-security-for-wordpress-X.Y.Z.zip google-security-for-wordpress/ -x "*.DS_Store"
```

`.distignore` lists what must never ship: `src/`, `tests/`, `docs/`, `node_modules/`, build configs, `STATE.md`, `PLAN-*.md`.

**Verify the archive rather than trusting it:**

- Extract it and compare SHA-256 against the working tree — the shipped `build/` must be the one compiled from the final sources.
- Run `php -l` on every PHP file inside it.
- Confirm every `GSWP_PLUGIN_DIR . 'includes/...'` require path resolves inside the archive.
- Confirm no `.DS_Store`, `tests/`, `docs/`, `src/` or `node_modules/` content leaked in.

## Manual test harnesses

`tests/manual/` holds small, self-contained scripts that run **inside a bootstrapped WordPress**, either through `wp eval-file <file>` or an MCP PHP-execution tool. They are operator tools, not an automated suite: they mutate a live site with temporary users, roles, forms and options, and they clean up after themselves.

- **Run them on staging, in order.**
- State persists between chunks in an option, not in variables. Setup refuses to run over leftover state; cleanup is idempotent and safe at any point, including after a mid-run failure.
- Each family has its own README: `README.md` (application passwords and core scopes), `README-gf-replacement.md`, `README-ff-replacement.md`.
- Provider chunks are numbered by provider: Gravity Forms 11–19 and 33–34, Fluent Forms 20–28, Contact Form 7 35, WS Form 36.

Three harness rules that have each cost a debugging session:

1. **Call `register_hooks()` explicitly after flipping a provider option mid-request.** Provider hooks are registered once at boot; a provider enabled later in the same request exists but is attached to nothing, and a driven submit then scores nothing.
2. **Reset host-plugin statics to their real sentinel.** WS Form caches groups, sections and fields in statics whose empty value is `false`, not `array()`. Resetting to `array()` leaves the sections pinned to the first form read, so every later submit validates its predecessor's fields — which looks exactly like a payment-specific defect.
3. **Reset OPcache after deploying a ZIP, then probe from a fresh request.** With `revalidate_freq=60`, a version check immediately after a deploy can read the old code and look like a failed install.

## Conventions this code follows

- **Read the host plugin's installed source before writing a binding to it.** Documentation-derived bindings were wrong three times on one plugin, across one version.
- **Every third-party option is read, reported and never written.** Filtering a host plugin's settings so its reCAPTCHA stands down round-trips to disk the moment anyone opens that settings screen; that is how Gravity Forms' keys were emptied in 2.20.4.
- **Never remove a host plugin's hooks.** Coexistence is reported, not enforced.
- **A refusal on an account-creating or payment form must be explicit.** A silent success-shaped refusal is acceptable only for spam filing on a non-sensitive form.
- **Fail open on configuration, fail closed on ambiguity only where the consequence is safe.** A half-configured plugin must not lock a site out; a payment that has already been captured must not be stranded.
- **Assert on what crosses the wire.** A test that checks for a string the code contains will pass against code that cannot work.

## Adding a form provider

1. Implement `GSWP_Form_Provider` — it is an **interface**, so `implements`, never `extends`.
2. Register the provider in `GSWP_Form_Provider_Registry::init()`.
3. Add `'provider_<id>_enabled' => '0'` to the settings defaults and add the id to the registry's holdback list.
4. Add per-provider threshold keys (`gswp_threshold_<prefix>_submit`, `_register`, `_account_update`, `_password` as applicable) to the REST payload and its allow-list, plus an internal-forms keyset.
5. Provide the coverage audit hooks — `forms()`, `form_is_eligible()`, `form_has_payment()`, `form_is_strict()`, `native_captcha_state()`, `form_is_internal()`, and optionally `form_policy()`, `last_rejection()`, `audit_notes()`.
6. MainWP needs no per-provider change: toggles flow through the generic `provider_enabled` map.
7. Add a `tests/manual/` chunk that drives the host's **real** submission pipeline, and keep the provider held back until that chunk reports clean coverage from real installs.

## Release checklist

1. Version bumped in all four locations.
2. `npm run build`, `npm run lint:js`, `php -l` on every changed PHP file.
3. Manual chunk for the changed surface run on staging, with results recorded.
4. STATE.md updated with a phase entry that separates **verified** from **not verified**.
5. ZIP built, extracted, hash-compared and lint-checked.
6. Provider defaults and holdback status re-read, not assumed.
