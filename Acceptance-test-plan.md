# Acceptance test plan

**Language / Тіл / Язык:** English · [Русский](Acceptance-test-plan-RU) · [Қазақша](Acceptance-test-plan-KK)

---

Spec §23 lists 47 testable acceptance criteria. This page is the contributor-facing map: which criterion is covered today, where the test lives, and which stage adds the rest.

> Status as of Stages 1–9 close (the MVP scope). Every MVP §23 criterion is gated by an automated test below; the remaining open rows are post-MVP per §24 or device-only verifications the JVM harness cannot replace.

## Coverage today

### Stage 1 — local core (T82–T85)

| §23 # | Criterion | Test |
|---:|---|---|
| #1 | App functions without network connectivity | `app/src/test/.../acceptance/T82` (no-network in Stage 1) |
| #4 | All data stored only on-device | `app/src/test/.../acceptance/T82` (same gate as #1) |
| #19 | Database is encrypted at rest | `app/src/test/.../acceptance/T83` (encrypted DB) |
| #20 | "Wipe all data" reliably clears every storage surface | `app/src/test/.../acceptance/T84` (wipe-all) |
| #21 | False alarm closure clears the active campaign | `app/src/test/.../acceptance/T85` (false-alarm closure) |

### Stage 2 — pattern engine (T47–T51)

| §23 # | Criterion | Test |
|---:|---|---|
| #12 | A system pattern from §A appendix matches an example sequence and produces the expected warning | `app/src/test/.../acceptance/PatternMatchAcceptanceTest` |
| #14 | A disabled pattern does not contribute to scoring | `app/src/test/.../acceptance/DisabledPatternAcceptanceTest` |
| #17 | Every warning shows ≥ 3 specific reasons (or all available reasons if fewer than 3 exist) | `app/src/test/.../acceptance/ExplainabilityAcceptanceTest` |
| §6.4 | Pattern bundles cannot contain executable code (parse-time rejection) | `core/patterns/src/test/.../PatternSecurityTest` |
| (E2E) | End-to-end FAST_ATTACK demo triggers ≥ 1 Stage-2 pattern with explanation | `app/src/test/.../acceptance/PatternEngineEndToEndTest` |

Existing Stage-1 criteria the Stage 2 work strengthens (no new tests, but more coverage):

- **#6** — `RiskSession` from related events. Stage 2's matcher produces additional links the correlator considers.
- **#10** — Recompute < 500 ms. Pattern matching latency is part of this budget; it's measured in `PatternEngineEndToEndTest`.

### Stage 3 — auto call observer (T01–T52)

Tests landed in `:app/src/test/.../acceptance/` (acceptance) and `:feature:calls/src/test/...` (unit + boundary). Spec section numbers in the table follow the **spec's** §23 numbering used in the plan, not the approximate numbering of the table below — the plan's per-task tests reference spec criteria #22, #25, #26, #27, #28, #45, and §17.0.3 / §20.1 directly.

| Criterion (spec §23) | Test |
|---|---|
| #22 — No `RECORD_AUDIO` permission anywhere | `NoAudioPermissionTest` (`:app` merged manifest) + `ManifestPrivacyBoundaryTest` (`:feature:calls` manifest fragment) |
| #25 — Auto call capture produces `CallEvent` with correct number / direction / `durationSec` within 2 s of the call ending | `Acceptance25AutoCaptureTest` (`:app`) + `Acceptance25LatencyTest` (`:feature:calls`) — Robolectric processing latency well under the spec's 2-s wall-clock budget; real-device measurement is part of Stage 9 |
| #26 — Multi-SIM `simSlot` propagates into the persisted `CallEvent` on Android 12+ | `Acceptance26MultiSimTest` (`:app` and `:feature:calls`) |
| #27 — Denied permissions fall back to manual entry without crashing | `Acceptance27DeniedPermissionsTest` (`:app`) + `Acceptance27DeniedFallbackTest` (`:feature:calls`) |
| #28 — Merged manifest does not claim the default-Phone or default-Call-Screening role; no `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS` | `Acceptance28NoDefaultPhoneRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:calls`) |
| #45 — Manual "I had a suspicious call" affordance reachable in one tap when auto capture is denied | Wired in `:app` `StatusScreen` + `StatusViewModel.recordSuspiciousCallStub()`; full Compose-UI reachability test deferred to Stage 8 when the manual-entry sheet UI lands |
| §17.0.3 — Foreground-service ongoing notification ("Watching for fraud signals — Last 24 h: N events, M alerts.") visible while the observer runs | `PassiveTransparencyNotificationTest` (`:app`) + `CallObserverServiceTest` / `CallObserverLifecycleTest` (`:feature:calls`) |
| §20.1 — Action-log entries record permission grants/denies and observer start/stop without phone numbers, SMS bodies, or any forbidden detail keys | `Stage3ActionLogTest` (`:app`) + `CallObserverActionLogTest` (`:feature:calls`); entity-level forbidden-keys invariant enforces this at construction time |
| §2.1 / §4.2.1 — `CallLog` projection is allowlisted to exactly five columns; voice-content columns are forbidden | `CallLogColumnAllowlistTest` (`:feature:calls`) |
| §5.1 — Auto-capture and manual-entry hash paths produce byte-identical `PhoneHash` for the same phone | `CallEntryDigestTest` (`:core:database`) |

Existing Stage-1 / Stage-2 criteria the Stage 3 work strengthens:

- **#5** — captures suspicious events. Stage 1 only covered manual entry; Stage 3 adds the auto path.
- **#10** — risk recomputed on new event. Auto-captured `CallEvent` triggers the same recompute path Stage 1 wired up (via the existing `StatusViewModel.refresh()` pipeline).

### Stage 4 — auto SMS observer (T01–T40)

Tests landed in `:app/src/test/.../acceptance/` (acceptance) and `:feature:sms/src/test/...` (unit + boundary). Spec section numbers in the table follow the **spec's** §23 numbering used in the plan, not the approximate numbering of the table below — the plan's per-task tests reference spec criteria #29, #30, #31, #32, #33, #34, #45, and §17.0.3 / §20.1 directly.

| Criterion (spec §23) | Test |
|---|---|
| #29 — Auto SMS capture produces correct `SmsEvent` (sender hash, body excerpt ≤ 200 chars, simSlot, category, keyword hits) within 2 s of arrival | `Acceptance29AutoSmsCaptureTest` (`:app`) + `SmsBroadcastReceiverTest` / `AutoSmsCaptureTest` (`:feature:sms`) — Robolectric processing latency well under the spec's 2-s wall-clock budget; real-device measurement is part of Stage 9 |
| #30 — Foreground-only content-provider sweep recovers a broadcast missed during app standby | `Acceptance30ColdLaunchSweepTest` (`:app`) + `Acceptance30SweepRecoveryTest` (`:feature:sms`) |
| #31 — Multi-SIM `simSlot` propagates into the persisted `SmsEvent` on Android 12+ | `Acceptance31MultiSimSmsTest` (`:app` and `:feature:sms`) |
| #32 — Denied SMS permissions fall back to manual paste without crashing | `Acceptance32DeniedSmsPermissionsTest` (`:app`) + `Acceptance32DeniedFallbackTest` (`:feature:sms`) |
| #33 — Merged manifest does not claim the default-SMS role (`SMS_DELIVER_ACTION`); no `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`, `SEND_SMS`; no receiver named `*DeliverReceiver` | `Acceptance33NoDefaultSmsRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:sms`) |
| #34 — No SMS-provider writes anywhere in the codebase | `Acceptance34NoSmsProviderWriteTest` (`:app`, source-tree scan rejecting `content://sms/sent` / `/draft` / `/outbox` / `/undelivered` / `/queued` / `/conversations` URIs and any `SmsManager.getDefault` / `sendTextMessage` / `sendMultipartTextMessage` / `sendDataMessage` call surface) |
| #45 — Manual "I had a suspicious SMS" affordance reachable in one tap when auto capture is denied | Wired in `:app` `StatusScreen` + `StatusViewModel.recordSuspiciousSmsStub()`; full Compose-UI sheet deferred to Stage 8 when the manual-entry UI lands |
| §17.0.3 — Ongoing transparency-notification body sums **calls + SMS** through `PassiveCounters` | `Stage4NotificationBodyReflectsSmsTest` (`:app`) + `PassiveNotificationCopySumsCallsAndSmsTest` (`:feature:sms`) |
| §20.1 — Action-log entries record sweep state changes and SMS permission grants without sender, body, phone number, URL, OTP, or user-typed text | `Stage4ActionLogTest` (`:app`) + `SmsObserverActionLogTest` (`:feature:sms`); entity-level forbidden-keys invariant enforces this at construction time |
| §5.1 — Sender salted-hash agreement between manual paste and auto capture | `SmsEntryDigestTest` (`:core:database`) |
| §2.1 / §16.3 — SMS body excerpt is silently truncated to 200 plaintext chars on the auto path and the cipher is ≤ 512 bytes at rest | `SmsBodyExcerptBoundaryTest` (`:feature:sms`) |
| §2.1 / §4.2.2 — `Telephony.Sms.Inbox` projection is allowlisted to exactly five columns | `SmsColumnAllowlistTest` (`:feature:sms`) |

Existing Stage-1 / Stage-2 / Stage-3 criteria the Stage 4 work strengthens:

- **#5** — captures suspicious events. Stage 3 added the auto call path; Stage 4 adds the auto SMS path.
- **#10** — risk recomputed on new event. Auto-captured `SmsEvent` flows through the same `CorrelationOrchestrator` recompute path as Stage 3 calls.

### Stage 5 — manual new-site entry (T01–T37)

Tests landed in `:app/src/test/.../acceptance/` (acceptance) and `:feature:web/src/test/...` (unit + boundary). The plan's per-task tests reference spec criteria #5, #18, #24, #45 and §5.4 / §16.4 / §20.1 / §22 / §2.1 directly.

| Criterion (spec §23) | Test |
|---|---|
| #5 — Manual web entry persists `domainHash` (salted, byte-identical with `ManualEntry.WebSubmitter`), `domainCanonical` (eTLD+1), and `webRiskScore` (orchestrator-computed, not the placeholder 0) | `Acceptance5ManualWebCaptureTest` (`:app`) + `WebManualCaptureTest` (`:feature:web`) |
| #18 — Post-site question marker (`post_site_question=triggered`) fires iff score ≥ HIGH_THRESHOLD (60); never at low / medium; also fires at critical | `Acceptance18PostSiteQuestionGatingTest` (`:app`) + `PostSiteQuestionTriggerTest` (`:feature:web`) |
| #24 — Persisted `domainCanonical` carries none of `/`, `?`, `#`, `://`, `:`, `@`, or whitespace, across 6 adversarial inputs (paths, queries, fragments, ports, userinfo, mixed case) | `Acceptance24NoFullUrlTest` (`:app`) + `DomainNormalizerBoundaryTest` (`:feature:web`) |
| #45 — Manual "I had a suspicious site" affordance reaches the action log in one tap from the home screen | `Acceptance45ManualSiteButtonTest` (`:app`) |
| §5.4 — Levenshtein-≤-2 lookalike detection against the in-APK KZ banks / authorities / telecoms catalog | `LookalikeDetectorTest` (`:feature:web`); seed-catalog invariants in `LookalikeSeedCatalogTest` |
| §16.4 — Canonical-form character-class invariant on persisted rows from every capture path | `WebEventCanonicalInvariantTest` (`:core:domain`) + cross-capture-path fixtures in the Stage 5 acceptance tests |
| §20.1 — Action log carries no domain / seed / URL / typed input; only state markers (`marker`, `distance`, `outcome`) survive on every web-pipeline emission | `WebActionLogBoundaryTest` (`:feature:web`) + `Stage5ActionLogTest` (`:app`) |
| §20.1 — `LookalikeMatch.toString` deliberately omits typed input and matched seed; only distance survives | `LookalikeMatchToStringTest` (`:feature:web`) |
| §22 Stage-5 budget — `:feature:web` normalizer + detector + resolver are pure-Kotlin / no Android deps, so deterministic-fixture tests run in the JVM test layer in milliseconds | `DomainNormalizerTest`, `LookalikeDetectorTest`, `DomainStatusResolverTest` (`:feature:web`) |
| §2.1 source scan — no `Intent.ACTION_VIEW`, no `HttpURLConnection`, no raw `URL(`, no `OkHttp` / `Retrofit` / `Volley`, no `WebView` / `WebViewClient` / `loadUrl` / `loadData` in `feature/web/src/main` or `app/src/main` | `Acceptance5NoUrlFetchTest` (`:app`) — source-tree scan that allows matches in comments only, never in executable source |

Existing Stage-1 / Stage-2 / Stage-3 / Stage-4 criteria the Stage 5 work strengthens:

- **#5** — captures suspicious events. Stage 5 adds the manual web path; the `WebEvent` flows through the same `CorrelationOrchestrator` recompute path as auto-captured calls and SMS.
- **#10** — risk recomputed on new event. Manually-captured `WebEvent` triggers the same recompute path Stage 1 wired up.

### Stage 6 — sync + signing (T01–T57)

Tests landed in `:core:crypto/src/test/...` (Ed25519 + canonical JSON + archive reader + verifier), `:core:sync/src/test/...` (downloader, store, settings, orchestrator, local importer, boundary), and `:app/src/test/.../acceptance/`. The plan's per-task tests reference spec criteria #1, #4, #20, §7.4, §7.5, §20.1, §2.1 directly.

| Criterion (spec §23) | Test |
|---|---|
| #1 — App launches and functions in airplane mode; sync state is sealed-off (`enabled=false / lastSyncAt=null / lastSyncResult=null` on fresh install; toggling on does not itself fire a network call) | `Acceptance1AirplaneModeUnchangedTest` (`:app`) |
| #4 — Zero outbound network traffic on default install: `SyncOrchestrator.runOnce` returns `SyncOutcome.Disabled` *before* the downloader is constructed when `SyncSettings.enabled = false` | `Acceptance4ZeroEgressDefaultTest` (`:app`, Robolectric — real `SyncOrchestrator` + throwing-downloader stub; defaults make the stub unreachable) |
| #20 — `Repositories.wipeAll(bundleStore = …)` clears the synced bundle store via the `BundleStoreLike` shim, in addition to the Stage-1 storage surfaces | `RepositoriesWipeAllBundleStoreTest` (`:core:database`) |
| §2.1 — `INTERNET` declared exclusively in `:core:sync`'s manifest; no telemetry SDK literal anywhere in production sources | `Acceptance2NoTelemetrySdkTest` (`:app`, JVM source-tree scan + merged-manifest scan) |
| §7.4 — `BundleVerifier` enforces the four checks in order (signature → per-file SHA-256 → supported `schemaVersion` → `minAppVersion`) and is all-or-nothing | `BundleVerifierTest` (`:core:crypto`) — each failure mode produces its own sealed-class variant |
| §7.4 — N=1 rollback semantics: activating a new bundle rotates `current` → `previous`; the older `previous` slot is overwritten; staging-and-rename activation is atomic | `BundleStoreTest` (`:core:sync`) |
| §7.5 — `local` channel tags imports `channel=local` regardless of manifest `source` field; the same verifier pipeline runs for both channels | `LocalBundleImporterTest` (`:core:sync`) |
| §20.1 — Sync action log carries only step labels (`sync_completed`, `sync_failed`, `local_bundle_imported`) and allowlisted key/value pairs; pins a forbidden-key set (`url`, `domain`, `host`, `ip`, `exception`, `message`, `cause`, `stacktrace`, `code`, `body`) and rejects URL / host / port substrings in any value | `SyncActionLogBoundaryTest` (`:core:sync`) |
| §7.5 — `SeedPatternLoader` overlays `filesDir/sync/current/patterns/*.json` onto the in-APK seed catalog and falls back to seeds when the overlay is absent | `SeedPatternLoaderTest` (`:core:sync`) |

### Stage 7 — export (T01–T40)

Tests landed in `:feature:export/src/test/...` and `:app/src/test/.../acceptance/`. Three §8.2 categories × four §8.5 wire formats × three §8.4 anonymization options. The per-task tests reference spec criteria #1, #15, #16, #20, §2.1, §8, §16.10, §17.5 directly.

| Criterion (spec §23) | Test |
|---|---|
| #1 — Export works in airplane mode; the redaction-preview-then-write path requires no network | `Acceptance1ExportOfflineTest` (`:app`) |
| #15 — The bytes the writer emits to the SAF document equal the bytes `ExportOrchestrator.preview(...)` rendered, on every §8.2 category × §8.5 format × §8.4 anonymization combination — SHA-256 byte-equality at every cell | `Acceptance15PreviewBytesEqualWrittenBytesTest` (`:app` — exhaustive 3 × 4 × 3 sweep) |
| #16 — Anonymization strips target values across all four formats: `NumbersLast4` keeps only the last four digits, `DomainZoneOnly` keeps only the eTLD-zone, `DatesDayOnly` rounds timestamps to local date; verified by post-anonymization regex scans per format | `Acceptance16AnonymizationStripsTargetValuesTest` (`:app`) |
| #20 — `Repositories.wipeAll(...)` clears `export_profile` rows | `Acceptance20ExportProfileWipedTest` (`:core:database`) |
| §2.1 — No production manifest declares `WRITE_EXTERNAL_STORAGE` or `MANAGE_EXTERNAL_STORAGE`; `:feature:export` is the only `openOutputStream` consumer | `Acceptance2NoExternalStorageTest` (`:app`, source-tree + merged-manifest scan; extended in Stage 8 to also cover `:feature:settings`'s permission-less manifest) |
| §17.5 — `ExportSheet` gates the "Save…" button until the user has scrolled the preview pane; the SAF write is not invokable before the user has acknowledged the preview | `ExportSheetGatingTest` (`:feature:export`) |
| §16.10 — `export_profile` Room table persists last category + format + anonymization options; survives across launches; cleared on wipe | `ExportProfileRepositoryTest` (`:core:database`) |

### Stage 8 — UX & acceptance (T01–T60)

Tests landed in `:feature:settings/src/test/...` (pure logic), `:app/src/test/.../acceptance/` (acceptance), and `:app/src/test/.../ui/` (Compose-tree shape). Twelve new acceptance tests aggregate into `Stage8AcceptanceSuite`.

| Criterion (spec §23) | Test |
|---|---|
| #2 — No registration on first launch: the OnboardingRoute → HomeRoute path carries no account prompt; no Activity in the merged manifest declares an account-related intent-filter; no Compose node carries *"Sign in"* / *"Log in"* / *"Register"* / *"Account"* | `Acceptance2NoRegistrationOnFirstLaunchTest` (`:app`) |
| #14 — Disabling a system pattern from the Patterns screen prevents it from contributing to scoring (revalidates Stage 2 via the production UI path) | `Acceptance14DisablePatternUiTest` (`:app`) |
| #17 — Every warning shows ≥ 3 specific reasons; fires the §13.1 fast-attack scenario through `runDemo()` and asserts ≥3 `Text` nodes tagged `Reason` on Campaign detail | `Acceptance17ExplainabilityRendersAtLeastThreeReasonsTest` (`:app`) |
| #18 — Post-call / post-SMS / post-site question prompts, no duplicate per campaign | `Acceptance18PostCallSmsSiteQuestionsTest` (`:app`) |
| #20 — Privacy screen's *Delete all data* action drives `Repositories.wipeAll(bundleStore = …)` end-to-end via the production UI path | `Acceptance20DeleteAllViaPrivacyTest` (`:app`) |
| #42 — No question below high: feeds a synthetic campaign at `RiskBand.MEDIUM` and asserts `QuestionFatigueGate.nextPrompt(...) == null` | `Acceptance42NoQuestionBelowHighTest` (`:app`) |
| #43 — At most three questions per campaign in 24 h: fires four prompt-eligible events and asserts `UserAnswerRepository` records ≤ 3 | `Acceptance43AtMostThreeQuestionsPerCampaignTest` (`:app`) |
| #44 — Wizard gating with `advancedRulesEnabled = false` (default): Home has no *Create pattern* entry and Campaign detail has no *Create pattern from this campaign* action; toggling on surfaces them | `Acceptance44WizardGatingTest` (`:app`) |
| #45 — Manual entry reachable in one tap from any main tab even with auto-capture permissions denied (extends Stage 5's `Acceptance45ManualSiteOneTapTest` to all three Home quick-action buttons) | `Acceptance45ManualEntryReachableHomeTest` (`:app`) |
| §22 Stage 8 — Onboarding order is the literal §22 sequence with SDK-inapplicable steps skipped (`OnboardingSequencer.steps()` returns 7 items on SDK 34, 6 on SDK 33, 5 on SDK 28) | `OnboardingSdkAwareSequenceTest` (`:app`) |
| §11.5 — Pause-before-action modal at critical: non-cancelable `AlertDialog` with `dismissOnClickOutside = false`, `dismissOnBackPress = false`, two buttons (*I'll pause* / *Show details*) | `PauseBeforeActionAtCriticalTest` (`:app`) |
| §19A — Educational cards once per 24 h and gated by `UserSettings.educationalCardsEnabled` | `EducationalCardOncePer24hTest` (`:app`) |
| §2.1 — `:feature:settings` declares zero permissions; no inline English literals in production UI sources | `Acceptance2NoExternalStorageTest` extended in Stage 8's T55 + `Stage8NoInlineEnglishLiteralsTest` (`:app`) |
| §7 (no legal verdict) — UI strings carry *"possible fraud"* / *"may be a scam"* phrasing, never *"is fraud"* / *"confirmed"* / *"scammer"* / *"criminal"* | `Stage8NoLegalVerdictTest` (`:app`) |

### Stage 9 — real-time alert surface (T01–T57)

Tests landed in `:feature:alerts/src/test/...` (channels, content, builders, activities, gates, cooldowns, dispatcher, pipeline, permission gates, onboarding helpers) and `:app/src/test/.../acceptance/` (wiring, latency, §23 #35–#41). Stage 9 also ships `scripts/verify-alert-latency.ps1` for on-device measurement.

| Criterion (spec §23) | Test |
|---|---|
| #35 — Critical-risk decision during a call → full-screen alert within 2 s | `AlertLatencyTest` (`:feature:alerts`, JVM budget for `AlertPipeline.onCallCaptured` → `AlertDispatcher.route`) + `Acceptance35CriticalDuringCallTest` (`:app`, full pipeline) |
| #36 — Critical-risk decision on SMS arrival → full-screen alert within 3 s | `AlertLatencySmsTest` (`:feature:alerts`) + `Acceptance36CriticalOnSmsTest` (`:app`) |
| #37 — High-risk decision → full-screen-intent notification within 5 s | `Acceptance37HighRiskTest` (`:app`) |
| #38 — Low / medium → no notification with sound or vibration; only the §17.0.3 ongoing notification visible | `AlertBandTest` (band routing) + `Acceptance38NoAlertBelowHighTest` (`:app`) |
| #39 — Overlay banner fires only when permission granted ∧ band == critical ∧ relevant foreground app detected; permission denied → full-screen alert still fires, app does not crash | `OverlayGateTest` (eight-row truth table) + `OverlayDeniedFullScreenStillFiresTest` + `Acceptance39OverlayGatingTest` (`:app`) |
| #40 — Loud failure: `POST_NOTIFICATIONS` denied → permanent in-app red banner + active monitoring disabled | `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` + `Acceptance40LoudFailureTest` (`:app`) |
| #41 — Passive monitoring is transparent: foreground-service ongoing notification stays visible with live event / alert counts; firing three critical alerts within 24 h yields *"Last 24 h: N events, 3 alerts."* | `Acceptance41PassiveTransparencyTest` (`:app`) |
| §4.4.4 — Cooldown: same campaign warned at most twice in 24 h | `CampaignCooldownTest` (`:feature:alerts`) |
| §17.0.1 — Privacy redaction: no raw phone / domain / OTP / SMS body fragment in the notification or activity content | `AlertContentTest` (`init`-time rejection) + `CriticalAlertActivityPrivacyTest` (Compose-tree assertion) |
| §2.1 — `:feature:alerts` manifest declares exactly `USE_FULL_SCREEN_INTENT` + `SYSTEM_ALERT_WINDOW`; no analytics SDK literals; no network-call literals | `AlertsManifestBoundaryTest` + `Stage9PrivacyBoundarySourceScanTest` + `Stage9MergedManifestTest` (`:app`) |
| §22 Stage 8 — `:feature:alerts` ships `OnboardingPermissionSteps.nextRequiredStep(...)`, `AlertPermissionRequester.justifications`, `AlertPermissionResultLogger.log(...)` for Stage 8's onboarding flow | `OnboardingPermissionStepsTest` + `AlertPermissionRequesterTest` + `AlertPermissionResultLoggerTest` |
| §4.4 — Capture-hook wiring: `:app.AntiFraudApplication.onCreate` installs `AlertPipeline.installInto(this)` which chains the `captureHookFactory` companions on `:feature:calls.CallObserverService` and `:feature:sms.SmsBroadcastReceiver`; each hook produces a new pipeline instance per call so `CorrelationOrchestrator` state is not shared | `Stage9CaptureHookWiringTest` (`:app`) |

## What's still open

With Stages 1–9 closed, the MVP-scoped §23 surface is fully gated by automated tests (see the per-stage tables above for the file paths). The remaining open work falls into three categories: **post-MVP features**, **on-device verification** that the JVM harness cannot replace, and **continuous boundaries** that every future PR must keep passing.

| Bucket | Criterion (spec §23) | Status / lands with |
|---|---|---|
| **Post-MVP feature** | #13 — user-created pattern matches an example sequence | Deferred per §24 (user-pattern wizard); §23 #44 currently pins the wizard gating behind `advancedRulesEnabled = false` (Stage 8 `Acceptance44WizardGatingTest`) |
| **On-device verification** | #10 — campaign recompute latency budget on a real device | JVM-equivalent timings hold via `AlertLatencyTest` / `AlertLatencySmsTest` + the §11.4 scoring layer; real-device measurement uses `scripts/verify-alert-latency.ps1` (Stage 9) |
| **On-device verification** | OEM matrix — alert surface fires on Samsung / Xiaomi / stock Pixel | Stage 9 ships the harness + minimal Pixel / One UI / MIUI rows; expanding the matrix (Huawei without GMS, additional OEMs) is post-MVP. See [Real-time alert surface](Real-time-alert-surface) |
| **On-device verification** | Battery-saver / Doze does not silently disable the observer service | Stage 3 declares `phoneCall` foreground-service type; Stage 3 onboarding wires `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`. Real-device coverage of OEM kill behavior is the script-driven manual cross-check |
| **Continuous boundary** | §2.1 — no analytics SDK literals, no forbidden permissions, no full URLs, no external storage, no audio, no a11y, manifest scope on every module | Pinned every commit by `Acceptance2NoTelemetrySdkTest`, `Acceptance2NoExternalStorageTest`, `AlertsManifestBoundaryTest`, `Stage9MergedManifestTest`, and the per-module manifest-boundary tests in `:feature:calls` / `:feature:sms` / `:feature:web` / `:feature:alerts` / `:feature:settings`. See [Privacy boundaries](Privacy-boundaries) |
| **Continuous boundary** | App rejects requests for permissions outside Appendix C | Manifest scan over the merged `:app` manifest + per-module manifests; new permissions require an explicit Appendix C update before they reach `main` |
| **Continuous boundary** | All §2.1 rules are covered by automated tests | Every privacy rule has at least one pinning test (see [Privacy boundaries](Privacy-boundaries)). New rules must land with a corresponding test in the same PR |
| **Release-only** | Build is reproducible from source | Release-gate check; not part of CI today |

> The §23 numbering throughout this page follows the spec's authoritative ordering. Where an earlier draft used approximate numbering, the per-stage tables above now point to actual test class names and module paths.

## Test conventions

- **Acceptance tests live in `:app`** under `app/src/test/kotlin/com/qalqan/antifraud/acceptance/` so they exercise the full data path.
- **`@RunWith(RobolectricTestRunner::class) + @Config(sdk = [34]) + org.junit.Test`** — JUnit 4 via the JUnit Vintage engine, matching the convention plugin's setup.
- **`Repositories.inMemory(ctx, InMemoryCryptoBox())`** for setup. Never instantiate `KeyStoreCryptoBox` in tests.
- **`@After` calls `repos.close()`** so each test owns its own database lifecycle.
- **Each criterion gets its own test class** named after the §23 number or the criterion gist. One concern per test.
- **Privacy-boundary tests are mandatory.** A new feature touching §2.1 must land with the test that proves the rule is held. See [Privacy boundaries](Privacy-boundaries).

## When this page changes

Update on each stage close: extend the relevant per-stage table with the new test class name + module path. Note any criteria a stage discovered cannot be tested as written (rare; document the deviation here, not in the spec). Stages 1–9 are now closed; new acceptance work lands as post-MVP follow-ups against the buckets above.
