# Privacy boundaries

**Language / Тіл / Язык:** English · [Русский](Privacy-boundaries-RU) · [Қазақша](Privacy-boundaries-KK)

---

This page is the contributor-facing companion to spec §2 ("Privacy and constraints"). The list of *what the app must never do* is not aspirational — every item below is a hard rule, and most have a corresponding test that the next person to touch the code must keep passing.

## The eight hard rules (§2.1)

| # | Rule | Why it matters |
|---|---|---|
| 1 | **No AI of any kind.** No cloud AI, no on-device AI, no inference frameworks, no ML model files. Risk scoring is pure rule-based. | The product promise is auditable, deterministic decisions. AI introduces non-determinism and a "trust the model" surface that the user cannot verify. |
| 2 | **No background egress.** No telemetry SDKs, no analytics, no crash reporters that send data. Sync is download-only and user-toggled. | The user must be able to use the app fully offline, and trust that nothing leaves the device they did not explicitly approve. |
| 3 | **No audio.** Never request `RECORD_AUDIO`. Never analyze voice. Never recognize speech. | Voice content is qualitatively more sensitive than metadata. The app does not need it to do its job. |
| 4 | **No accessibility service.** Never request the accessibility role. Never read messenger conversations. | A11y permission lets an app see every screen. Asking for it would invalidate the entire trust model. The web-channel decision (see [Web channel](Web-channel)) explicitly rules out a11y for that reason. |
| 5 | **No full URLs.** Store eTLD+1 only. No paths, no query strings, no cookies, no logins, no passwords, no banking data. | Paths and query strings carry tracking IDs, session tokens, and content the user did not consent to share. The eTLD+1 alone is sufficient for lookalike detection. |
| 6 | **No advertising or tracking SDKs.** | Same family as rule 2. The app has no third-party SDK that loads remote code on launch. |
| 7 | **No legal verdict.** The app says "possible fraud", never "fraud confirmed". | The app is a friendly nudge, not an authority. False positives are inevitable; presenting them as verdicts would do more harm than good. |
| 8 | **Manual entry is fallback only.** The product value is automatic capture (calls, SMS) plus real-time alerts. Manual paste is a permission-denied / retroactive fallback, not a primary path. | Real users won't use a paste-it-yourself fraud detector. Automatic observation is what makes the product viable. |

These rules are non-negotiable. A code change that crosses one of these requires explicit re-litigation, not a workaround.

## How rules become tests

Per CLAUDE.md, *"Privacy boundary tests are not optional. Every feature that touches a privacy hard rule (§2.1) must come with a test that proves the hard rule is held."*

Concrete tests that exist or are planned:

| Rule | Test in repo | Status |
|---|---|---|
| #1 (No AI) | dependency check: no inference framework dep on the classpath | implicit via `:core:patterns` having zero Android deps + Stage 6 will block on classpath |
| #2 (No egress) | manifest scan: only `INTERNET` (Stage 6) is declared, no analytics SDK | landing with Stage 6 |
| #3 (No audio) | manifest scan: no `RECORD_AUDIO` permission ever | **shipped Stage 3** — `NoAudioPermissionTest` (`:app` merged manifest), reinforced by `ManifestPrivacyBoundaryTest` in `:feature:calls` and `:feature:sms` |
| §2.1 / §16.3 (SMS body excerpt ≤ 200 chars) on the auto path | unit test in `:feature:sms` | **shipped Stage 4** — `SmsBodyExcerptBoundaryTest` |
| §2.1 / §4.2.2 (SMS `Inbox` column allowlist) | unit test in `:feature:sms` | **shipped Stage 4** — `SmsColumnAllowlistTest` |
| §2.1 (no default-SMS role, no `RECEIVE_MMS` / `RECEIVE_WAP_PUSH` / `SEND_SMS`, no `DeliverReceiver`) | merged-manifest scan | **shipped Stage 4** — `Acceptance33NoDefaultSmsRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:sms`) |
| §2.1 (no SMS-provider writes anywhere in the codebase) | source-tree scan | **shipped Stage 4** — `Acceptance34NoSmsProviderWriteTest` |
| #4 (No a11y) | manifest scan: no `BIND_ACCESSIBILITY_SERVICE`; manifest has no `<service>` of `AccessibilityService` | by absence (no a11y dep in tree); explicit manifest-scan test still planned (Stage 9) |
| #5 (No full URLs) — canonical form contains none of `/`, `?`, `#`, `://`, `:`, `@`, whitespace | §23 #24 / §16.4 / `DomainNormalizerBoundaryTest` (`:feature:web`), `Acceptance24NoFullUrlTest` (`:app`) | **shipped Stage 5** |
| §2.1 (No `Intent.ACTION_VIEW`, no `WebView`, no HTTP fetcher anywhere in production sources) | source-tree scan over `feature/web/src/main` and `app/src/main` | **shipped Stage 5** — `Acceptance5NoUrlFetchTest` |
| §20.1 (Action log never carries domain, seed, URL, or user-typed input) | per-entry forbidden-key scan on every web-pipeline action-log emission | **shipped Stage 5** — `WebActionLogBoundaryTest` (`:feature:web`) + `Stage5ActionLogTest` (`:app`) |
| §20.1 (`LookalikeMatch.toString` deliberately omits typed input and matched seed; only distance survives) | unit test on `LookalikeMatch.toString` | **shipped Stage 5** — `LookalikeMatchToStringTest` (`:feature:web`) |
| §16.4 (`WebEvent.init` enforces the canonical-form character-class invariant on every persisted row regardless of capture path) | cross-capture-path fixtures (auto-pipeline + `ManualEntry.WebSubmitter`) | **shipped Stage 5** — `WebEventCanonicalInvariantTest` (`:core:domain`) |
| #5 (SMS body excerpt ≤ 200 chars) | unit test in `:core:database` | shipped Stage 1, kept passing through Stage 2 |
| #6 (No tracking SDKs) | dependency-tree check: no GoogleAnalytics / Firebase / Adjust / etc. | implicit; will become explicit pre-Stage-6 |
| #7 (No legal verdict) | UI string scan: warning copy uses "possible" / "may be" wording, never "is fraud" | landing with Stage 8 / Stage 9 UI strings |
| Export contains exactly what redaction preview showed | acceptance test: the bytes of the exported file equal the bytes the redaction preview rendered | landing with Stage 7 export |

## Where the boundary actually lives in code

- **`:core:domain`** — entity types use `PhoneHash`, `SenderHash`, `DomainHash` as inline value classes. Plaintext numbers and senders never appear in entities; the encrypted display name is a separate field that the §17 UI may render but the §8 export must redact.
- **`:core:database`** — SMS body excerpts are encrypted at rest via `CryptoBox`, and bounded to 200 chars at insertion time (Stage 1 Phase 5 / Phase 6). The retention purger deletes events older than 30 days; pattern overrides survive that purge but are wiped by `Repositories.wipeAll()` (Stage 2 T38). `CallEntryDigest` (Stage 3) exposes the per-install salt that `ManualEntry` writes, so auto-capture (`:feature:calls`) and manual entry produce byte-identical `PhoneHash` values for the same phone number — verified by `CallEntryDigestTest`.
- **`:core:patterns`** — the typed `ScenarioPattern` carries no field that could store executable code. The parser rejects unknown operators and unsupported event types so a downloaded pattern cannot smuggle behavior past the schema. See [Pattern engine](Pattern-engine) and [Update packages and signing](Update-packages-and-signing).
- **`:feature:calls`** (Stage 3) — the call-log reader uses a five-column allowlisted projection (`NUMBER`, `TYPE`, `DATE`, `DURATION`, `PHONE_ACCOUNT_ID`). `TRANSCRIPTION`, `VOICEMAIL_URI`, `GEOCODED_LOCATION`, and `CACHED_*` columns are explicitly forbidden by `CallLogColumnAllowlistTest`. The phone number from the system `TelephonyCallback` is intentionally dropped (Android 10+ no longer delivers it on that callback anyway); the number is only ever sourced from `CallLog` after `IDLE`, normalized, salted-hashed, and never stored in plaintext. The merged manifest carries no intent filter claiming the default-Phone / default-Call-Screening role, no `BIND_INCALL_SERVICE`, no `BIND_SCREENING_SERVICE`, no `CALL_PHONE`, and no `PROCESS_OUTGOING_CALLS` — pinned by `Acceptance28NoDefaultPhoneRoleTest` and `ManifestPrivacyBoundaryTest`. The action-log entries for permission grants/denies and observer state changes use the `ApplicationActionLogEntry` invariant, which rejects forbidden detail keys (`phone`, `phoneNumber`, `phoneNormalized`, `smsBody`, `body`, `domain`, `url`, `otp`, `code`, `userText`, …) at construction time.
- **`:feature:sms`** (Stage 4) — the content-provider sweep reads **only** `ADDRESS`, `BODY`, `DATE`, `SUBSCRIPTION_ID`, `_ID` from `Telephony.Sms.Inbox`. `THREAD_ID`, `READ`, `STATUS`, `TYPE`, `ERROR_CODE` are explicitly forbidden by `SmsColumnAllowlistTest`. The merged manifest carries **no** intent filter claiming the default-SMS role (`SMS_DELIVER_ACTION`); **no** `RECEIVE_MMS`; **no** `RECEIVE_WAP_PUSH`; **no** `SEND_SMS`; and **no** receiver suffixed `DeliverReceiver` — pinned by `Acceptance33NoDefaultSmsRoleTest` and `ManifestPrivacyBoundaryTest`. No SMS-provider writes anywhere in the codebase: `Acceptance34NoSmsProviderWriteTest` is a source-tree scan that rejects `content://sms/sent` / `/draft` / `/outbox` / `/undelivered` / `/queued` / `/conversations` URIs and any `SmsManager.getDefault` / `sendTextMessage` / `sendMultipartTextMessage` / `sendDataMessage` call surface. The SMS body excerpt is silently truncated to 200 plaintext chars before AEAD encryption, and the cipher is asserted ≤ 512 bytes at rest (`SmsBodyExcerptBoundaryTest`). Action-log entries for SMS permission grants / denies and sweep state changes never carry sender, body, phone number, URL, OTP / code, or user-typed text — same `ApplicationActionLogEntry` invariant as Stage 3, re-checked end-to-end by `Stage4ActionLogTest`. The sender salted hash that auto-capture produces is byte-identical to the hash that `ManualEntry.SmsSubmitter` produces (via the new `SmsEntryDigest`), verified by `SmsEntryDigestTest` in `:core:database`.
- **`:feature:web`** (Stage 5) — codifies the §4.3 manual-only web channel. The module declares **no** permissions and has no Android-Internet capability surface: there is no `Intent.ACTION_VIEW` issued, no `HttpURLConnection` / `URL(` / `OkHttp` / `Retrofit` / `Volley` import, and no `WebView` / `loadUrl` / `loadData` call site anywhere in the module's production sources — proven by the source-tree scan in `Acceptance5NoUrlFetchTest` over `feature/web/src/main` and `app/src/main`. The domain seed catalog (18 KZ banks / authorities / telecoms) and the 14-entry public-suffix snapshot ship as in-APK constants — Stage 6 will hand domain seed-list updates to the download-only sync client, but as of Stage 5 there is no domain-related network I/O of any kind. `DomainNormalizer` reduces any typed input to its eTLD+1 canonical form, and the §16.4 character-class invariant (no `/`, `?`, `#`, `://`, `:`, `@`, or whitespace in the persisted `domainCanonical`) is enforced both at the normalizer's boundary test and at `WebEvent.init` regardless of which capture path produced the event. `WebEntryDigest` shares its per-install salt with `ManualEntry.WebSubmitter`, so the same canonical domain yields a byte-identical `DomainHash` from either path. The `WebObserverActionLog` interface deliberately exposes no method that accepts a domain, a URL, or user-typed text — only state markers (`manualSubmitted`, `questionTriggered`) and the Levenshtein distance int (`lookalikeTriggered(distance)`). `LookalikeMatch.toString` mirrors the same discipline at the value-object level: it surfaces the distance but never the typed input or the matched seed.
- **`:app`** — the demo importer reads only in-memory fixtures and the wipe button calls `Repositories.wipeAll()`. The status screen reads in-memory state plus permission-state and battery-optimization-exempt readings (Stage 3) plus the Stage 5 web counter row and "I had a suspicious site" affordance; nothing is exported or transmitted.

## What the boundary forbids by construction

The hard rules also dictate things the project structure makes physically impossible:

- The pure-JVM modules (`:core:domain`, `:core:scoring`, `:core:correlation`, `:core:patterns`) can't depend on Android APIs by definition. That includes any Android-only AI / a11y / network surface.
- `WRITE_EXTERNAL_STORAGE` and `MANAGE_EXTERNAL_STORAGE` are never declared. Exports go through `ACTION_CREATE_DOCUMENT` (Stage 7), which puts the user in control of the destination.
- Foreground services declare their type explicitly. Android 14+ enforces this; on older versions we still declare it for honesty about what the service is doing.

## When this page changes

Update this page when:

- a hard rule is restated more precisely (e.g. "200-char SMS excerpt" gets a different cap);
- a new test gates a hard rule;
- a Stage adds a new permission and the table above needs a new row;
- a hard rule is *almost* crossed and the workaround is interesting enough to document so future readers don't repeat the near-miss.

Do **not** update this page just because a non-§2.1 rule changed. This page is for the immovable rules.
