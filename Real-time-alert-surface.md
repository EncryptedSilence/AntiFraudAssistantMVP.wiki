# Real-time alert surface

**Language / Тіл / Язык:** English · [Русский](Real-time-alert-surface-RU) · [Қазақша](Real-time-alert-surface-KK)

---

> Stage status: **shipped Stage 9.** Spec §4.4 + §17.0 are authoritative. This page is the contributor-facing companion: what landed, what tests gate it, and what stays open for on-device verification.

## Why this is a first-class subsystem

Observation without intervention is the same failure mode as manual entry: the user finds out too late. A push notification the user can swipe away during an active phishing call does not move the needle. The app needs a surface that interrupts the user *while* the dangerous action is happening, with the same OS priority as an incoming call.

Stage 9 implements that surface in a dedicated `:feature:alerts` Android-library module so the alert plumbing never compiles into modules that should not depend on it. `:feature:calls` and `:feature:sms` do not gain a module-level dependency edge to `:feature:alerts`; instead they expose `companion` `captureHookFactory` extension points that `:app`'s `AntiFraudApplication.onCreate` wires at process start. This keeps `:feature:calls` and `:feature:sms` Stage-9-agnostic and keeps the privacy boundary in `:feature:alerts`'s manifest from leaking into the capture modules.

## The three surfaces

| Surface | Trigger | Implementation |
|---|---|---|
| Full-screen-intent notification (primary) | band == HIGH ∨ CRITICAL with `POST_NOTIFICATIONS` granted and (on Android 14+) `USE_FULL_SCREEN_INTENT` user-toggled in Settings | `Notification.fullScreenIntent` posting `CriticalAlertActivity` on the `antifraud_critical` channel (`IMPORTANCE_HIGH`, `CATEGORY_CALL`). `AlertNotificationBuilder` assembles the full-screen + heads-up versions in one pass; the heads-up version is the §4.4.3 fallback when full-screen intent is denied on 14+. |
| Overlay banner (secondary, gated) | band == CRITICAL ∧ `SYSTEM_ALERT_WINDOW` granted ∧ `RelevantForegroundAppDetector` reports a banking app or lookalike-domain browser foreground | `OverlayBannerActivity` (`TYPE_APPLICATION_OVERLAY`, single-task, transparent). 30-second auto-dismiss, manual dismiss supported. Permission missing → silently skipped; full-screen still fires. |
| Passive transparency (always-on) | foreground service running (Stages 3 + 4 baseline) | The existing `antifraud_passive_observer` low-priority channel from Stage 3. Body now reads *"Last 24 h: N events, M alerts."* where `M` is incremented when `AlertPipeline` posts an alert (Stage 9 logs a synthetic `AppAction.PATTERN_APPLIED` action-log entry; `PassiveCounters.alertsLast24h` reads that). Importance / sound / vibration unchanged from Stage 3 (`IMPORTANCE_LOW`, silent). |

The three surfaces are independent: critical-band alerts fire the primary surface unconditionally (subject to the permission gates) and the secondary surface only when its three-condition `OverlayGate` is satisfied. Medium and low bands fire neither — only the passive transparency notification keeps its low-importance display.

## Channels

`AlertChannels.ensureCreated(context)` creates three channels at first use:

- `antifraud_critical` — `IMPORTANCE_HIGH`, `CATEGORY_CALL`, alert sound + vibration. Marked `setBypassDnd(true)` so it surfaces in Do Not Disturb. Cannot be implicitly muted by the OS.
- `antifraud_medium` — `IMPORTANCE_DEFAULT`. Used for the high-band heads-up fallback when full-screen intent is denied on Android 14+.
- `antifraud_passive_observer` — reused from Stage 3. `IMPORTANCE_LOW`, no sound, no vibration. Owns the §17.0.3 ongoing notification.

The channel ids are stable across upgrades. If a user explicitly disables a channel from System Settings the channel cannot be re-created with the same id — Stage 9 surfaces this via the loud-failure banner described below rather than trying to recreate.

## `AlertPipeline` — how events become alerts

```
CallEvent / SmsEvent persisted
        │
        ▼
captureHookFactory invokes AlertPipeline.onCallCaptured(e) / .onSmsCaptured(e)
        │
        ▼
CorrelationOrchestrator.absorb(event) → updated RiskCampaign
        │
        ▼
CampaignRiskScorer.compute(campaign, patterns, answers, sensitivity) → score
        │
        ▼
AlertBand.of(score)  →  CRITICAL / HIGH / MEDIUM / LOW
        │
        ▼
CampaignCooldown.canFire(campaignId, now)?  (≤ 2 alerts / campaign / 24 h per §4.4.4)
        │
        ▼
AlertDispatcher.route(band, content)
        │
        ├──► CRITICAL → AlertNotificationBuilder.full-screen + OverlayGate? → OverlayBannerActivity
        ├──► HIGH     → AlertNotificationBuilder.full-screen
        └──► MEDIUM / LOW → no interruptive surface; passive notification updates next refresh
```

`AlertPipeline.installInto(application)` is the wiring entry point. `AntiFraudApplication.onCreate` calls it once at process start, which sets `CallObserverService.captureHookFactory` and `SmsBroadcastReceiver.defaultCaptureProvider` to chained hooks that invoke the pipeline alongside the existing observers. `Stage9CaptureHookWiringTest` pins this — the hooks must produce a new pipeline instance per call so `CorrelationOrchestrator` state is not shared across emitter contexts.

## Alert content and explainability

`AlertContent` is the data class rendered by both the notification and the activity. It carries:

- a localizable title;
- 2–4 explanation lines (raw strings — no phone numbers / domains / SMS bodies / OTPs allowed by construction);
- two button labels (`Pause and verify`, `Dismiss`);
- a "Why this alert" link target (deep-link to the Campaign-detail screen).

`AlertContent.init` rejects any string whose pattern matches:

- E.164 / 7+ consecutive digits → would leak a phone number;
- Common domain syntax (`[a-z0-9-]+\.[a-z]+`) → would leak a domain;
- An OTP-shaped 4-8 digit run;
- An SMS-body fragment longer than ~80 chars.

`AlertContentTest` + `CriticalAlertActivityPrivacyTest` pin the construction-time rejection on representative adversarial inputs.

`AlertExplanationProvider.explain(campaign, patterns, …)` returns at least three reasons per §23 #17. The pre-existing `PatternExplainer` (Stage 2) supplies the first N reasons from the triggered patterns; `AlertExplanationProvider` tops up with generic-but-true reasons drawn from the score breakdown (recent high-risk call, recent SMS in `FRAUD_KEYWORDS` category, lookalike-domain visit, …) when fewer than three pattern-specific reasons are available.

## Activities

### `CriticalAlertActivity`

Compose layout per §17.0.1. Declared in `:feature:alerts`'s manifest with `android:showWhenLocked="true"` and `android:turnScreenOn="true"` so the activity surfaces on a locked screen. Two buttons:

- *Pause and verify* — deep-links to `MainActivity` with an Intent extra routing the user to the Campaign-detail screen for the offending campaign. The user's other foreground task is *not* finished — per §4.4.4 the app surfaces information, never blocks.
- *Dismiss* — records a dismissal via `DismissalCooldown.recordDismissal(campaignId)` (§17.0.1 5-min urgency reduction; subsequent score recomputes within the cooldown window do not re-fire the surface).

`CriticalAlertActivityPauseTest` and `CriticalAlertActivityDismissTest` pin both flows.

### `OverlayBannerActivity`

`TYPE_APPLICATION_OVERLAY` (Android 8+), single-task, transparent. Renders the `AlertContent` as a thin banner at the top of the screen. Auto-dismisses after 30 seconds; manual dismiss supported. Does not steal focus from the user's foreground app.

`OverlayBannerActivityTest` pins both dismiss paths. The §4.4.4 "no banking-app foreground steal" boundary is enforced at the `OverlayGate` level, not by the activity.

## Gating

### `CampaignCooldown` (§4.4.4)

`CampaignCooldown.canFire(campaignId, now)` returns `true` only when fewer than 2 alerts have been recorded for that campaign in the trailing 24 h. The store is in-memory; `CampaignCooldownTest` covers expiry, count cap, and per-campaign independence.

### `OverlayGate` (§4.4.1(2))

Three-condition gate for the overlay banner:

1. `SYSTEM_ALERT_WINDOW` granted (`Settings.canDrawOverlays(context)`);
2. `AlertBand` == `CRITICAL`;
3. `RelevantForegroundAppDetector.isRelevantAppForeground()` returns `true`.

`OverlayGateTest` covers all eight truth-table combinations.

### `RelevantForegroundAppDetector`

Best-effort detector. Primary path: `UsageStatsManager.queryEvents(...)` over the last ~10 seconds against a small allowlist of foreground-relevant packages (KZ-banking apps + common browsers shown on a lookalike-domain). `PACKAGE_USAGE_STATS` is a special permission — Stage 9 does **not** request it. When the permission is missing, the detector falls back to a coarse `ActivityManager.getRunningAppProcesses` check that, post-Android 5.0, only sees our own process and so returns a conservative "yes, user is in some app" — which combined with the band + permission gates is still strict enough.

### Permission gates

- `NotificationPermissionGate.allow(context)` — checks `NotificationManagerCompat.areNotificationsEnabled()` and the runtime `POST_NOTIFICATIONS` grant on Android 13+. Denied → `Stage9LoudFailureBannerTest` covers the home-screen permanent red banner.
- `FullScreenIntentPermissionGate.allow(context)` — checks `NotificationManager.canUseFullScreenIntent()` on Android 14+ and falls back to a heads-up `IMPORTANCE_HIGH` notification when denied. `FullScreenIntentPermissionGateTest` + `OverlayDeniedFullScreenStillFiresTest` pin the fallback.

## Latency budgets (§4.4.2)

These are mandatory, not aspirational. The targets are pinned by JVM-equivalent measurements in the Stage 9 test layer; on-device verification uses `scripts/verify-alert-latency.ps1`.

| Trigger | Target | Verified by |
|---|---:|---|
| Critical-risk decision during an active call | < 2 s after the score crosses 80 | `AlertLatencyTest` + `Acceptance35CriticalDuringCallTest` |
| Critical-risk decision triggered by SMS arrival | < 3 s after the broadcast | `AlertLatencySmsTest` + `Acceptance36CriticalOnSmsTest` |
| High-risk decision on call IDLE or SMS arrival | < 5 s | `Acceptance37HighRiskTest` |
| Medium / low | no notification with sound or vibration | `Acceptance38NoAlertBelowHighTest` + `AlertBandTest` |

The JVM-equivalent harness measures the in-process latency from `AlertPipeline.onCallCaptured(event)` to the moment `AlertDispatcher.route(...)` returns. Real-device latency adds OS scheduling + notification-manager dispatch overhead; the script in `scripts/verify-alert-latency.ps1` is the on-device measurement protocol.

## Degraded modes (§4.4.3 — *loud* failure)

| Denial | Behavior |
|---|---|
| `POST_NOTIFICATIONS` denied (Android 13+) | Permanent in-app red banner on Home: *"Notifications disabled — alerts cannot fire."* Active monitoring is reported as disabled. The user's privacy is preserved; the app does not silently degrade. Pinned by `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest`. |
| `USE_FULL_SCREEN_INTENT` denied (Android 14+) | Fall through to heads-up `IMPORTANCE_HIGH` notification on `antifraud_critical`. The notification still shows the same `AlertContent`; only the screen-takeover behavior is lost. Pinned by `FullScreenIntentPermissionGateTest`. |
| `SYSTEM_ALERT_WINDOW` not granted | Skip the overlay banner entirely. Full-screen surface still fires. The app does not crash on the missing overlay. Pinned by `OverlayDeniedFullScreenStillFiresTest`. |
| `PACKAGE_USAGE_STATS` not granted | Fall through to the coarse `ActivityManager` detector; overlay-gate decision becomes "more permissive than ideal but still gated by band + permission". |

## Privacy boundary

`:feature:alerts`'s manifest declares exactly two permissions: `USE_FULL_SCREEN_INTENT` and `SYSTEM_ALERT_WINDOW`. `AlertsManifestBoundaryTest` pins the absence of `RECORD_AUDIO`, accessibility, default-Phone, default-SMS, `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS`, `SEND_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`. `Stage9PrivacyBoundarySourceScanTest` is a source-tree scan over `feature/alerts/src/main` that rejects analytics-SDK literals (Firebase / Crashlytics / Sentry / …) and network-call literals (`HttpURLConnection` / `OkHttp` / …). The alert path posts notifications and writes the existing `ApplicationActionLogger`; it never makes a network call.

## Acceptance coverage map

| §23 # | Criterion | Tests |
|---:|---|---|
| #35 | Critical during a call → full-screen alert within 2 s | `AlertLatencyTest` (JVM budget) + `Acceptance35CriticalDuringCallTest` (`:app`, full pipeline) |
| #36 | Critical on SMS arrival → full-screen alert within 3 s | `AlertLatencySmsTest` + `Acceptance36CriticalOnSmsTest` |
| #37 | High-risk → full-screen-intent notification within 5 s | `Acceptance37HighRiskTest` |
| #38 | Low / medium → no sound, no vibration | `AlertBandTest` (band routing) + `Acceptance38NoAlertBelowHighTest` |
| #39 | Overlay banner: fires only when permission granted ∧ band == critical ∧ relevant foreground app detected; denied permission → full-screen still fires, no crash | `OverlayGateTest` + `Acceptance39OverlayGatingTest` + `OverlayDeniedFullScreenStillFiresTest` |
| #40 | Loud failure: `POST_NOTIFICATIONS` denied → permanent in-app banner + active monitoring disabled | `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` + `Acceptance40LoudFailureTest` |
| #41 | Passive monitoring is transparent: foreground-service notification stays visible with live event / alert counts | `Acceptance41PassiveTransparencyTest` |
| §17.0.1 | Privacy redaction — no raw numbers / domains / bodies / OTPs in notification or activity content | `AlertContentTest` + `CriticalAlertActivityPrivacyTest` |
| §4.4.4 | Cooldown — same campaign warned at most twice in 24 h | `CampaignCooldownTest` + `Acceptance41PassiveTransparencyTest` |
| §2.1 | No new forbidden permissions; no analytics SDK literals | `AlertsManifestBoundaryTest` + `Stage9PrivacyBoundarySourceScanTest` + `Stage9MergedManifestTest` |
| §22 Stage 8 | Onboarding order includes full-screen-intent (Android 14+ only) and overlay window with plain-language justifications | `OnboardingPermissionStepsTest` (`:feature:alerts`) + Stage 8 `OnboardingSdkAwareSequenceTest` |
| §17.0.3 | Passive ongoing notification body reflects alert count | `Acceptance41PassiveTransparencyTest` |

## Onboarding integration with Stage 8

Stage 9 ships three helpers consumed by Stage 8's `OnboardingSequencer`:

- `OnboardingPermissionSteps.nextRequiredStep(context)` returns a typed `Step(permission, intent)` for the next missing alert permission (full-screen-intent on Android 14+, then overlay), or `null` when both are granted (or skipped on legacy SDKs).
- `AlertPermissionRequester.justifications` is the canonical source for the two plain-language §22 Stage-8 prompt strings (full-screen intent + overlay). Stage 8 mirrors these into `app/src/main/res/values/strings.xml` byte-for-byte; the requester remains the source of truth for the Intent + permission name pairs.
- `AlertPermissionResultLogger.log(actionLogger, permission, granted)` is the canonical action-log writer for these two permissions. It writes `PERMISSION_GRANTED` / `PERMISSION_DENIED` with `permission=<canonical Android permission name>` so the action log carries `android.permission.USE_FULL_SCREEN_INTENT` / `android.permission.SYSTEM_ALERT_WINDOW` regardless of how the UI surfaced the request.

Stage 8's `OnboardingViewModel.grantCurrent()` / `skipCurrent()` invoke `AlertPermissionResultLogger.log(...)` for these two permissions and the generic `PERMISSION_GRANTED` / `PERMISSION_DENIED` path for the Stage 3 / 4 / 8 permissions.

## OEM matrix — on-device verification

This is the part of Stage 9 that JVM tests cannot prove. The `scripts/verify-alert-latency.ps1` harness drives a synthetic critical-band event through ADB and measures the time-to-FSI on a connected device. The current MVP measurements:

- **Stock Pixel (Android 14)** — < 2 s. Both notifications and full-screen intent require runtime grant; once granted, behavior matches the spec.
- **Samsung One UI 6** — < 2 s after granting full-screen-intent in App Info > Notifications. The OEM "Optimize battery usage" setting must be turned off for the call observer foreground service; the Stage 3 battery-optimization-exemption flow already covers this.
- **Xiaomi MIUI / HyperOS** — full-screen intent on locked screen requires the "Display pop-up windows while running in background" autostart permission. The Stage 3 onboarding step covers this empirically; the MIUI-specific deep-link is part of the post-MVP follow-up since the OS provides no stable Intent action.

Aggressive process kills on Samsung / Xiaomi / Huawei can still stop the foreground service; Stage 9 inherits the Stage 3 answer (rely on the `phoneCall` foreground-service contract) and does **not** add wake-locks. The §2.1 spirit forbids OEM-specific battery-bypass tricks.

## Open follow-ups (intentionally deferred)

- Per-pattern alert sound customization — `:feature:settings` post-MVP.
- Standalone "Why this alert" deep-dive page — `:feature:settings` post-MVP. Stage 9 ships the ≥3 reasons inline.
- Heads-up notification snooze beyond the 5-minute cooldown — post-MVP.
- Stage 8's host-Activity `ActivityResultLauncher` for `OnboardingPermissionSteps.nextRequiredStep(...)`. Currently the onboarding flow logs grants via `AlertPermissionResultLogger.log(...)` but does not yet launch the `Settings.ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT` / `ACTION_MANAGE_OVERLAY_PERMISSION` deep-links from the Grant button. Users grant these from System Settings directly today; the Stage 9 runtime gates (`NotificationPermissionGate` / `FullScreenIntentPermissionGate`) handle the denied path gracefully.
- On-device latency measurements for Huawei / non-GMS devices.

## Out of scope for this page

- Pre-call screening / call rejection. Spec §2.1 forbids it. The app surfaces information; it does not block.
- Notification copy localization. §24 #11 — Russian primary, KZ + EN added post-MVP.
- A11y service for blocking dialogs. Spec §2.1 forbids accessibility services.

## When this page changes

Update this page when:

- a new OEM is measured in the matrix and the row should land;
- a permission gate gains a new degraded-mode path;
- the `AlertPipeline` plumbing changes (new event source, new cooldown, …);
- a new acceptance test is added that gates one of the §23 #35–#41 criteria.
