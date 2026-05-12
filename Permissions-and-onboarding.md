# Permissions and onboarding — **Stages 3 + 4 + 5 shipped; Stage 9 still planned**

**Language / Тіл / Язык:** English · [Русский](Permissions-and-onboarding-RU) · [Қазақша](Permissions-and-onboarding-KK)

---

> Stage status: **Stages 3 (calls), 4 (SMS), and 5 (web — no new permissions) shipped; Stage 9 (alert surface) still planned.** Spec Appendix C is the authoritative permission matrix. This page is the UX-side companion: what gets requested, when, what the rationale screen says, and what happens when the user denies.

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
| `USE_FULL_SCREEN_INTENT` (Android 14+) | 9 | full-screen-intent activity | install-time, but Android 14+ may require user toggle in Settings | overlay-only at critical level |
| `SYSTEM_ALERT_WINDOW` | 9 | overlay banner at critical | yes — special permission with system Settings flow | full-screen intent only |
| `FOREGROUND_SERVICE_DATA_SYNC` | 6 / 9 | sync + alert service type | install-time | n/a |
| `INTERNET` | 6 | sync client | install-time | sync disabled |

Explicitly **not** requested: `RECORD_AUDIO`, `CAMERA`, accessibility role, default-Phone role, default-SMS role, default-Call-Screening role, `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS`, `SEND_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`, `WRITE_EXTERNAL_STORAGE`, `MANAGE_EXTERNAL_STORAGE`. See [Privacy boundaries](Privacy-boundaries).

## Onboarding UX (open)

The first-launch flow needs to:

1. Explain what the app does in plain language. No marketing.
2. Walk through each runtime permission as it's relevant — never bulk-request.
3. For each permission: show what unlocks if granted, what degrades gracefully if denied. The user must be able to deny without breaking the app.
4. Show an honest estimate of "what this app is observing right now" (the always-running ongoing notification mirrors this — see [Real-time alert surface](Real-time-alert-surface)).
5. Let the user revisit any permission decision later from Settings.

Open questions for Stage 8 (Settings) and Stage 9 (alert surface):

- **Order of asks.** Should permissions be requested sequentially during onboarding, or lazily as features are first used? Lazy is friendlier but bumps the first-real-use experience with a system dialog.
- **Rationale-screen copy.** §24 #11 — Russian primary, KZ + EN added post-MVP. The first-pass copy will be a placeholder until UX review.
- **Permission revocation handling.** When the user revokes a permission later, the app needs to detect this on next foreground entry and show a degraded-state banner rather than silently failing.
- **Battery-saver / Doze interaction.** Some OEM battery savers stop foreground services aggressively. Does onboarding nudge the user to whitelist the app, and if so, how does the copy explain the trade-off honestly?
- **First-run demo.** Stage 1 already ships a demo-data button that produces synthetic events without any permissions. Should onboarding offer to run that demo immediately so the user sees value before being asked for anything?

## Out of scope for this page

- The actual alert surface — that lives in [Real-time alert surface](Real-time-alert-surface).
- The §17 home-screen layout. Pinned passive-first per §17.1; the permission state surfaces there as a status row.
- The settings UX for sensitivity, retention, and pattern enable/disable. Stage 8.

## When this page becomes a design doc

When Stages 3, 4, 8, and 9 each ship, fill in:

- the actual rationale-screen copy for each permission (after UX review);
- screenshots of the onboarding flow per OEM;
- the test plan for granted-vs-denied behavior on each permission;
- the privacy-boundary test that confirms denied-permission code paths cannot exfiltrate via a fallback (e.g. a denied SMS read does not silently fall back to a clipboard scrape).
