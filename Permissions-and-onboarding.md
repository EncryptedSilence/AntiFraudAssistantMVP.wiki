# Permissions and onboarding

**Language / Тіл / Язык:** English · [Русский](Permissions-and-onboarding-RU) · [Қазақша](Permissions-and-onboarding-KK)

---

> Stage status: **Stages 3 (calls), 4 (SMS), 5 (web — no new permissions), 8 (onboarding flow), and 9 (alert permissions) all shipped.** Spec Appendix C is the authoritative permission matrix and §22 Stage 8 is the authoritative onboarding order. This page is the UX-side companion: what gets requested, when, what the rationale screen says, and what happens when the user denies.

## Stage 1 + Stage 2 baseline

Stage 1 and Stage 2 ran entirely without runtime permissions: the Compose status screen and demo importer only read in-memory fixtures, Room + SQLCipher use internal storage, and no observer or notification channel existed yet. Onboarding through Stage 2 was "install the APK, open it, run a demo".

## Stage 3 — calls (shipped)

Stage 3 introduces the first runtime permissions and the first foreground service. The permission flow lives in `:feature:calls` and is wired into `:app` via `MainActivity.onResume`, which starts `CallObserverService` only when `CallObserverPermissions(this).state() == GRANTED`.

What's shipped:

- `CallObserverPermissions` exposes a tri-state (`DENIED` / `PARTIAL` / `GRANTED`) over the §4.2.1 runtime pair (`READ_PHONE_STATE` + `READ_CALL_LOG`).
- `PermissionRequester` declares the `requestList()` for first-run (the runtime pair plus `POST_NOTIFICATIONS` on Android 13+) and a `summarize(grants)` mapping from the system's grant response to the tri-state.
- `BatteryOptimizationPrompt` opens `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` for the user; `isExempt(context)` reports the post-decision state via `PowerManager`.
- The home screen renders a §17.7 status banner: *"Auto call capture: on"* / *"…partial — some permissions missing"* / *"…off — manual entry only"*, with a battery-optimization warning underneath when the exemption is not granted.
- `CallObserverActionLog` records `PERMISSION_GRANTED` / `PERMISSION_DENIED` / `SETTING_CHANGED { auto_call_capture: running|stopped }` entries through the existing `ApplicationActionLogger`. Forbidden detail keys (`phone`, `phoneNumber`, body keys, URL keys, …) are rejected at entity construction, so a misspelled key cannot leak a phone number.
- The §17.0.3 ongoing notification (low-importance, no sound, no vibration) is visible whenever the foreground service runs, advertising the `phoneCall` service type honestly.
- Acceptance gates: `Acceptance27DeniedPermissionsTest` (`:app`) confirms that denied / partial state is reported correctly and `CallObserverService.start/stop` does not crash without permissions; `Acceptance28NoDefaultPhoneRoleTest` (`:app`) and `ManifestPrivacyBoundaryTest` (`:feature:calls`) pin the merged manifest's "no default-Phone role" boundary.

What's still open inside Stage 3 scope but explicitly deferred:

- The first-run onboarding *UI flow* (rationale screens, sequential request ordering) lands with Stage 8 settings UX. Stage 3 ships the permission *state* and the home-screen *banner*, not the multi-screen onboarding wizard.
- A `SubscriptionManager.OnSubscriptionsChangedListener` re-registration loop for hot-swapped SIMs is a Stage 4 follow-up. Stage 3's multi-SIM registration is passive: enumeration happens once at service start.
- Boot-completed start of the observer is post-MVP. Stage 3 starts on first foreground; if the OS kills the service during background, the next foreground entry restarts it.

## Stage 4 — SMS (shipped)

Stage 4 introduces the SMS observer permissions. Both runtime permissions are restricted permissions on Google Play; the MVP ships as a stand-alone APK (per §24 #10), so this is not a blocker. Play-policy re-verification is a post-MVP task.

What's shipped:

- `SmsObserverPermissions` exposes a tri-state (`DENIED` / `PARTIAL` / `GRANTED`) over the §4.2.2 runtime pair (`RECEIVE_SMS` + `READ_SMS`).
  - `GRANTED` — both runtime permissions granted; the broadcast receiver fires on arrival and the foreground-only `SmsContentProviderSweeper` runs every 60 s while the app is in foreground.
  - `PARTIAL` — exactly one of the two granted; status banner says *"Auto SMS capture: partial — some permissions missing"*.
  - `DENIED` — neither granted; status banner says *"Auto SMS capture: off — manual paste only"*.
- The first-run permission chain extends the Stage 3 sequence: notifications → `READ_PHONE_STATE` → `READ_CALL_LOG` → `RECEIVE_SMS` → `READ_SMS`. Battery-optimization exemption stays as in Stage 3.
- `:app` adds an "Auto SMS capture" status row alongside the Stage 3 call row, plus an "I had a suspicious SMS" manual button (§23 #45) reachable in one tap when auto capture is denied.
- `SmsObserverActionLog` records `PERMISSION_GRANTED` / `PERMISSION_DENIED` / `SETTING_CHANGED { auto_sms_capture: running|stopped }` entries; the same `ApplicationActionLogEntry` invariant guarantees no sender, body, phone number, URL, OTP, or user-typed text leaks into the log.
- The §17.0.3 ongoing transparency notification body now sums calls + SMS through the extended `PassiveCounters`. Importance, sound, and vibration settings are unchanged from Stage 3 (`IMPORTANCE_LOW`, no sound, no vibration).
- Acceptance gates: `Acceptance32DeniedSmsPermissionsTest` (`:app`) and `Acceptance32DeniedFallbackTest` (`:feature:sms`) confirm that denied / partial state never crashes the app and falls back to manual paste; `Acceptance33NoDefaultSmsRoleTest` (`:app`) and `ManifestPrivacyBoundaryTest` (`:feature:sms`) pin the merged manifest's "no default-SMS role" boundary.

## Stage 5 — web (shipped, no new permissions)

Stage 5 ships the manual web-channel observer and introduces **no** new runtime or manifest permissions. The web channel is manual-only per v2 §4.3 — the spec keeps the automatic-capture channel decision (VPN / DNS interception / accessibility) open as a post-MVP item, and Stage 5 honors that by shipping the data model + capture pipeline + privacy contract without committing to any of those open channel options. Onboarding order is unchanged from Stage 4 (notifications → `READ_PHONE_STATE` → `READ_CALL_LOG` → `RECEIVE_SMS` → `READ_SMS`); there is no Stage 5 step.

What changes on the home screen:

- The §17.7 permission banner does **not** gain a third "Auto web capture" row — there is no web permission to display, and the channel is manual-only.
- A new counter row reads *"Web visits captured: N"*, parallel to the Stage 3 call counter and Stage 4 SMS counter; it is driven by `WebEventRepository.listSince(EPOCH).count()` via the existing `StatusViewModel`.
- A new **"I had a suspicious site"** button (§23 #45) sits next to the Stage 3 "I had a suspicious call" and Stage 4 "I had a suspicious SMS" affordances, reachable in one tap from the home screen. Tapping it opens a minimal Compose `WebEntrySheet` (single text field + Submit / Cancel) that drives the full `WebManualCapture` pipeline (normalize → seen-check → lookalike → resolve `DomainStatus` → score → persist).
- Action-log markers from the web pipeline (`manualSubmitted`, `lookalikeTriggered(distance)`, `questionTriggered`, `manual_site_button_tapped`) flow through the existing `ApplicationActionLogger` and carry no domain / seed / URL / typed input by construction.

The §17.0.3 ongoing transparency notification body is unchanged in Stage 5 — it still reads *"Last 24 h: N events, M alerts."* and still sums calls + SMS through `PassiveCounters`. The web count surfaces only on the status screen for now; folding it into the notification body is a Stage 6 home-screen UX consolidation.

## Stage 8 — onboarding flow (shipped)

Stage 8 ships the multi-screen onboarding flow that Stage 3 deferred. The flow is data-driven by a pure `OnboardingSequencer` in `:feature:settings`, and the host UI is `OnboardingRoute` + `OnboardingViewModel` in `:app`. First-launch routing: when `UserSettings.onboardingCompleted = false`, `AntifraudApp`'s `NavHost` routes to `OnboardingRoute` instead of `HomeRoute`. Completion sets `onboardingCompleted = true` and routes to `HomeRoute`.

### The seven-step order

Per §22 Stage 8 the order is literal and sequential, never bulk-requested. `OnboardingSequencer.steps()` returns the SDK-applicable subset; `nextStep(grantedSoFar)` returns the next required step or `null` when complete.

1. **Notifications** — `POST_NOTIFICATIONS` on Android 13+. Justification: *"Lets us show fraud alerts and the ongoing 'watching for fraud signals' notification."* Skipped on Android 12 and earlier. Denial path: §4.4.3 loud failure (Stage 9 — permanent in-app red banner, active monitoring reported as disabled). See [Real-time alert surface](Real-time-alert-surface).
2. **Phone** — `READ_PHONE_STATE`. Justification: *"Lets us see when a call starts and ends so we can warn you while it's happening."* Denial path: auto call capture stays off; status banner says *"Auto call capture: partial — some permissions missing"*; manual-entry button reachable in one tap.
3. **Call log** — `READ_CALL_LOG`. Justification: *"Lets us see the calling number after the call ends to detect lookalikes and repeats."* Denial path: same as Phone (Phone-only is a `PARTIAL` state).
4. **SMS** — `RECEIVE_SMS` + `READ_SMS` requested as a single rationale step. Justification: *"Lets us scan incoming SMS for fraud keywords and authority spoofing — never to read normal conversations."* Denial path: auto SMS capture off; manual paste reachable in one tap.
5. **Full-screen intent** (Android 14+ only). Justification copy comes from `AlertPermissionRequester.justifications` in `:feature:alerts` — Stage 8 mirrors the two strings into `strings.xml` byte-for-byte so the rationale shown matches the canonical Stage 9 phrasing. Skipped on Android 13 and earlier. Denial path: fall through to heads-up `IMPORTANCE_HIGH` notification (Stage 9 `FullScreenIntentPermissionGate`).
6. **Overlay window** — `SYSTEM_ALERT_WINDOW` (special permission via `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`). Justification copy also from `AlertPermissionRequester.justifications`. Denial path: skip the overlay banner entirely; full-screen alert still fires (Stage 9 `OverlayGate`).
7. **Battery-optimization exemption** — existing `BatteryOptimizationPrompt.intent(...)` from Stage 3. Justification: *"Lets us keep watching for fraud signals when the screen is off."* Denial path: status screen warning that the foreground service may be killed in the background.

### Per-step UX contract

Each step in `OnboardingRoute`:

- Shows the step's title + one-line plain-language justification + a step counter (*"Step 3 of 6"* on Android 14+ where all steps apply; *"Step 3 of 4"* on Android 12 where notifications and full-screen intent are skipped).
- Renders three actions: **Grant** (kicks off the system permission request or the relevant `Settings.ACTION_…` deep-link), **Skip** (records `PERMISSION_DENIED` and advances), and an implicit **Back** through `OnboardingSequencer`'s pure transitions.
- Records the result via `OnboardingViewModel.grantCurrent()` / `skipCurrent()`. For the two Stage-9-owned permissions (full-screen intent, overlay) the viewmodel routes the result through `AlertPermissionResultLogger.log(actionLogger, "android.permission.USE_FULL_SCREEN_INTENT" | "android.permission.SYSTEM_ALERT_WINDOW", granted)` so the action log carries the canonical Android permission name regardless of how the UI surfaced the request. For the other steps it writes a generic `PERMISSION_GRANTED` / `PERMISSION_DENIED` with `step=<step_name>`.
- Surfaces no marketing copy, no account flow, no terms-of-service screen. §23 #2 forbids a registration prompt; `Acceptance2NoRegistrationOnFirstLaunchTest` pins this end-to-end.

### Resolved Stage 8 decisions

The open Stage-8 / Stage-9 questions from earlier drafts of this page are now resolved:

- **Order of asks.** Sequential, in the §22 Stage 8 literal order. Bulk-request was rejected because each step needs its own justification card.
- **Rationale-screen copy.** English ships now; `values-ru/` and `values-kk/` stubs land as empty resources, to be populated by translation per §24 #11.
- **Permission revocation handling.** When the user revokes a permission later, `MainActivity.onResume` re-reads `CallObserverPermissions` / `SmsObserverPermissions` and the §17.7 banner updates. The user can re-run onboarding for any step via Privacy → *Reset permissions* — which clears `UserSettings.onboardingCompleted` so the next launch routes back through `OnboardingRoute`.
- **Battery-saver / Doze interaction.** Step 7 explicitly. The trade-off copy is honest: *"Without this, Android may kill the watcher when the screen is off."*.
- **First-run demo.** Out of scope for onboarding — the demo importer is a Settings-screen affordance, not a first-launch detour. Onboarding's job is to get the user to a working passive-state Home screen with consent.

`OnboardingSdkAwareSequenceTest` (`:app/src/test/.../acceptance/`) pins the SDK-aware ordering: on a Robolectric `Build.VERSION.SDK_INT = 34` the sequencer returns the seven steps; on `SDK_INT = 33` it returns six (no full-screen intent); on `SDK_INT = 28` it returns five (no notifications, no full-screen intent).

## Stage 9 — alert permissions (shipped)

Stage 9 introduces the alert surface (see [Real-time alert surface](Real-time-alert-surface)). The two new permissions and the runtime-gate helpers all live in `:feature:alerts`:

- **`USE_FULL_SCREEN_INTENT`** — install-time on Android 13 and earlier; on Android 14+ the user must additionally toggle *Allow full-screen notifications* in the app's notification settings. `FullScreenIntentPermissionGate.allow(context)` returns the live state via `NotificationManager.canUseFullScreenIntent()`. Denial path: full-screen alert is replaced by a heads-up `IMPORTANCE_HIGH` notification on the `antifraud_critical` channel.
- **`SYSTEM_ALERT_WINDOW`** — special permission granted via `Settings.ACTION_MANAGE_OVERLAY_PERMISSION`. `Settings.canDrawOverlays(context)` returns the live state. Denial path: the overlay banner is silently skipped; the full-screen alert still fires.

The §4.4.3 "loud failure" rule is the privacy-friendly stance on the *primary* permission: when `POST_NOTIFICATIONS` is denied (Android 13+), Stage 9's `NotificationPermissionGate.allow(context)` returns `false`, the Home screen shows a permanent in-app red banner *"Notifications disabled — alerts cannot fire."*, and active monitoring is reported as disabled. The app does not silently degrade. `Stage9LoudFailureBannerTest` pins this.

`PACKAGE_USAGE_STATS` is **not** requested. The `RelevantForegroundAppDetector` (overlay-banner foreground-app gate) uses `UsageStatsManager` when the permission happens to be granted by the user, and falls back to a coarse `ActivityManager` detection when it is not. Stage 9 does not deep-link to `Settings.ACTION_USAGE_ACCESS_SETTINGS`; the fallback path is good enough for MVP.

## Permission matrix (per Appendix C)

| Permission | Stage | Purpose | Granular consent? | Denial degradation |
|---|---|---|---|---|
| `READ_PHONE_STATE` | **3 (shipped)** | observe `TelephonyCallback` / `PhoneStateListener` for call-state transitions | yes — single rationale | observer stays off; status banner says "Auto call capture: partial — some permissions missing"; manual-entry button reachable in one tap |
| `READ_CALL_LOG` | **3 (shipped)** | read `NUMBER` / `TYPE` / `DATE` / `DURATION` / `PHONE_ACCOUNT_ID` on `IDLE` | yes — separate rationale | observer stays off; same degraded banner as above |
| `POST_NOTIFICATIONS` | **3 (shipped for the §17.0.3 transparency notification)** + 9 (alert surface) | the ongoing observer notification (Stage 3) + the alert surface (Stage 9) | yes — single rationale on Android 13+ | service still runs; the ongoing notification simply is not shown |
| `FOREGROUND_SERVICE` | **3 (shipped)** | required to start a foreground service | install-time | n/a |
| `FOREGROUND_SERVICE_PHONE_CALL` | **3 (shipped)** | declares the foreground-service type on Android 14+ | install-time | n/a |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | **3 (shipped)** | used by the battery-optimization-exemption intent | install-time | exemption not granted; status screen surfaces a warning; the service may be killed in the background |
| `RECEIVE_SMS` | **4 (shipped)** | receive `SMS_RECEIVED_ACTION` broadcasts (not the default-SMS-app-only `SMS_DELIVER_ACTION`) | yes — single rationale | observer stays off; status banner says "Auto SMS capture: partial — some permissions missing"; manual-paste button reachable in one tap |
| `READ_SMS` | **4 (shipped)** | foreground-only content-provider sweep over `Telephony.Sms.Inbox` to recover broadcasts missed during app standby | yes — separate rationale | partial: live broadcasts still arrive, sweep recovery does not |
| *(no new permission)* | **5 (shipped, no permission)** | manual web-channel capture — `WebManualCapture` pipeline driven by a Compose entry sheet, no automatic capture | n/a — manual-only per §4.3 | n/a — channel is already opt-in by tap |
| `USE_FULL_SCREEN_INTENT` | **9 (shipped)** | full-screen-intent target activity (`CriticalAlertActivity`) | install-time on ≤ 13; user-toggled in app notification Settings on Android 14+ | full-screen alert replaced by heads-up `IMPORTANCE_HIGH` notification on the `antifraud_critical` channel; verified by `FullScreenIntentPermissionGateTest` |
| `SYSTEM_ALERT_WINDOW` | **9 (shipped)** | overlay banner at critical (`OverlayBannerActivity`) — three-condition gate (band + permission + relevant foreground app) | yes — special permission via `Settings.ACTION_MANAGE_OVERLAY_PERMISSION` | overlay silently skipped; full-screen surface still fires; app does not crash; verified by `OverlayDeniedFullScreenStillFiresTest` |
| `INTERNET` | **6 (shipped)** | sync client | install-time; declared exclusively in `:core:sync`'s manifest | sync stays at `SyncOutcome.Disabled` (default `enabled = false`) |

Explicitly **not** requested: `RECORD_AUDIO`, `CAMERA`, accessibility role, default-Phone role, default-SMS role, default-Call-Screening role, `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS`, `SEND_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`, `WRITE_EXTERNAL_STORAGE`, `MANAGE_EXTERNAL_STORAGE`. See [Privacy boundaries](Privacy-boundaries).

## Out of scope for this page

- The actual alert surface — that lives in [Real-time alert surface](Real-time-alert-surface).
- The §17 home-screen layout. Pinned passive-first per §17.1; the permission state surfaces there as a status row.
- The Settings-screen toggles for sensitivity / module enable / educational cards / advanced rules — that lives in `:feature:settings` and surfaces via `SettingsRoute`.

## When this page changes

Update on any of:

- a new permission is declared in a module manifest (rare — see [Privacy boundaries](Privacy-boundaries) for the §2.1 list of permissions that are forbidden by construction);
- the onboarding order changes (any change here triggers an `OnboardingSdkAwareSequenceTest` update);
- a denial path's degradation behavior changes (e.g. a new banner copy, a new fallback notification channel);
- an OEM-specific deep-link is added to a Settings step.
