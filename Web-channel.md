# Web channel — Stage 5 design doc (manual capture)

**Language / Тіл / Язык:** English · [Русский](Web-channel-RU) · [Қазақша](Web-channel-KK)

---

> Stage status: **Stage 5 shipped the manual capture path.** Spec v2 §4.3 still keeps the automatic-capture mechanism (VPN-based DNS sinkhole, accessibility-based address-bar reading, or accepted blind spot) explicitly open — that decision stays a post-MVP item. Stage 5 ships everything the spec asks for at v0.4 without committing to any of the open automatic-capture options: the data model, the normalizer, the lookalike detector, the salted-hash domain identity, the seen-list checker, the capture orchestrator, the action log, and the post-site question trigger marker.

## What ships in Stage 5

A new `:feature:web` Android-library module that declares **no** permissions and has no Android-Internet capability surface. The full normalize → seen-check → lookalike → status-resolve → score → persist pipeline runs entirely on the manual entry path driven by a Compose `WebEntrySheet` on the home screen.

### `DomainNormalizer` + `PublicSuffixSnapshot`

`DomainNormalizer` reduces any typed input to its eTLD+1 canonical form. The pipeline is deterministic: trim → lowercase → strip scheme / userinfo / path / query / fragment / port → resolve eTLD+1 against an in-APK [`PublicSuffixSnapshot`](#) with a single-label fallback for inputs that contain no recognized suffix.

The snapshot ships **14** entries covering the KZ-relevant authorities, the country codes the seed catalog needs, and a small set of generic gTLDs:

```
kgd.gov.kz, gov.kz, edu.kz, com.kz, org.kz, net.kz
kz, kg, ru, uz
com, org, net, io
```

The result type is a sum: `Canonical(value)` for happy paths, `Empty` for blank input, `Invalid` for unparseable inputs.

### `LookalikeDetector` + `LookalikeSeedCatalog`

`LookalikeDetector` runs the textbook two-row Levenshtein algorithm (O(min(m,n)) memory) and walks an in-APK `LookalikeSeedCatalog` of **18** entries, returning the lowest-distance match or `null` when nothing is within range. Distance is constrained to **1..2** at construction time: distance 0 (the seed itself, not a lookalike) and distance ≥ 3 (not visually confusable) are rejected at `LookalikeMatch.build`.

Seeds shipped:

- **12 KZ banks** — Halyk, Kaspi, ForteBank, Jysan, Eurasian, BCC, Freedom, Altyn, Bereke, RBK, Sberbank-KZ, Otbasy.
- **2 authorities** — `kgd.gov.kz`, `egov.kz`.
- **4 telecoms** — Kcell, Beeline-KZ, Tele2-KZ, Altel.

`LookalikeMatch.toString` deliberately omits the typed input and the matched seed — only the distance survives, so action-log entries that include this object cannot leak the domain the user typed.

### `WebEntryDigest` — salted-hash domain identity

Lives in `:core:database:manual` and shares its per-install salt with the existing `ManualEntry.WebSubmitter`. The same canonical domain produces a byte-identical `DomainHash` regardless of which capture path produced it, so domain-keyed correlation works across both paths. This is the same shared-salt pattern that Stage 3 introduced for calls (`CallEntryDigest`) and Stage 4 introduced for SMS (`SmsEntryDigest`).

### `DomainSeenChecker` + `DomainStatusResolver`

- `DomainSeenChecker.isNew(hashHex)` walks `web.listSince(EPOCH)` to test whether the hashed domain already exists in the local store. The `EPOCH` lookback is deliberate — "new" here means *the user has never visited this canonical domain before*, not *in the last 24 h*.
- `DomainStatusResolver` folds the `(isNew, lookalikeMatch)` pair into a single `DomainStatus`: `NEW`, `SUSPICIOUS`, or `KNOWN`. This is the source of truth for downstream UX and scoring decisions.

Seen + lookalike still resolves to `KNOWN` — the user has already visited this domain before, so it's not surprising; scoring handles the rest via other signals.

### `WebManualCapture` orchestrator

Runs the full pipeline end-to-end: normalize → tentative-build (with `KNOWN` placeholder) → seen-check via `DomainSeenChecker` → lookalike-detect via `LookalikeDetector` → resolve final `DomainStatus` → rebuild with the resolved status → persist via `WebEventRepository`. Returns a `WebCaptureOutcome`: `Saved(event)` for the happy path; `Rejected.Empty` for blank input; `Rejected.Invalid` for unparseable strings. The UI layer renders distinct feedback for each.

### `WebObserverActionLog`

Three operations on top of `ApplicationActionLogger`: `manualSubmitted()`, `lookalikeTriggered(distance: Int)`, `questionTriggered()`. **None of them accept or log the typed domain, the matched seed, the URL, or the user's raw input** — only state markers and the Levenshtein distance survive. The §20.1 boundary test on every action-log entry the web pipeline emits pins the forbidden-key set: `domain`, `host`, `url`, `input`, `seed`, `sender`, `body`, `phone`, `code`, `otp`, `text` — none may appear in any details map.

### `PostSiteQuestionTrigger`

`maybeRecord(score)` writes a `post_site_question=triggered` action-log marker iff `score ≥ 60` (the §5.5.1 HIGH_THRESHOLD); at low/medium it stays silent. The Q1/Q2/Q3 UI itself lands in Stage 8 / 9 — Stage 5 only records the trigger condition so the action log carries the full chain of custody from "user typed a domain" to "Stage 9 question fired".

### `:app` integration

- `:app` depends on `:feature:web`; the merged manifest introduces **no** new permissions.
- A "Web visits captured: N" counter row sits on the status screen alongside the Stage 3 call row and the Stage 4 SMS row.
- An **"I had a suspicious site"** button (§23 #45) sits next to the Stage 3 / 4 manual-entry affordances, reachable in one tap from the home screen. Tapping it opens a minimal Compose `WebEntrySheet` (single text field + Submit / Cancel) that drives `WebManualCapture` and surfaces the `WebCaptureOutcome` to the UI with distinct success / rejection feedback.

## Privacy contract (§2.1 + §16.4 + §20.1)

- **No full URLs.** The canonical form contains none of `/`, `?`, `#`, `://`, `:`, `@`, or any whitespace character. Pinned by `DomainNormalizerBoundaryTest` (`:feature:web`) and `Acceptance24NoFullUrlTest` (`:app`) over six adversarial inputs (paths, queries, fragments, ports, userinfo, mixed case). The invariant is re-enforced at `WebEvent.init` regardless of which capture path produced the event (`WebEventCanonicalInvariantTest` in `:core:domain`).
- **No URL fetcher.** No `Intent.ACTION_VIEW`, no `HttpURLConnection`, no raw `URL(`, no `OkHttp` / `Retrofit` / `Volley`, no `WebView` / `WebViewClient` / `loadUrl` / `loadData` anywhere in `feature/web/src/main` or `app/src/main`. Pinned by `Acceptance5NoUrlFetchTest` — a source-tree scan that allows matches in comments only, never in executable source.
- **Action log carries no identifiers.** No domain, no seed, no URL, no user-typed input — only state markers (`marker`, `distance`, `outcome`). Pinned by `WebActionLogBoundaryTest` (`:feature:web`) and `Stage5ActionLogTest` (`:app`).
- **Cross-path hash agreement.** `WebManualCapture` (auto-pipeline) and `ManualEntry.WebSubmitter` (manual-paste fallback) produce byte-identical `DomainHash` values for the same canonical domain — verified on shared adversarial fixtures.

## What stays deferred (post-MVP, §4.3)

The original three candidate mechanisms remain on the table for a post-MVP automatic-capture path. They are summarized below for traceability so future readers don't re-litigate the analysis from scratch.

### Option A — `VpnService` DNS sinkhole

Stand up a local-only `VpnService` that intercepts DNS resolution. The app sees every hostname the device queries; the user's traffic is not actually proxied — DNS is observed and forwarded.

**Pros**
- No special permission beyond `BIND_VPN_SERVICE` (which the user explicitly approves once).
- No browser dependency — covers any app that resolves a hostname.
- No URL paths — DNS shows hostnames only, which already aligns with the eTLD+1-only rule.

**Cons**
- Conflicts with system VPN apps the user may already have (Android allows only one active VPN). The "always on" flag is a dealbreaker if the user runs a corporate VPN.
- Some users perceive a "VPN connection" notification as suspicious; we'd need clear in-app copy explaining why.
- We see queries from background processes (analytics, ad SDKs in other apps) that we don't care about. Filtering noise is necessary.
- DNS-over-HTTPS bypasses us silently. Coverage degrades as DoH adoption grows.

### Option B — Accessibility service address-bar reading

Use an `AccessibilityService` to read the URL bar of supported browsers when the user is in one.

**Status: rejected by §2.1.** Spec §2.1 hard rule: no accessibility service. This option stays rejected unless the spec is changed, which would also require re-justifying the original "no a11y" decision. Documented here so future readers don't re-litigate.

### Option C — Accept the blind spot

Don't observe web traffic automatically at all. Stage 5's manual capture path is the in-product realization of this option for the MVP: the pattern engine still has call + SMS + manual web signals, and the lookalike-domain pattern fires when the user types a suspicious-site entry through the Stage 5 sheet.

## Decision criteria for the automatic-capture path

When the post-MVP automatic-capture decision is made, it should answer:

- Does the chosen mechanism work on the OEM matrix the project actually targets (Samsung, Xiaomi/MIUI, Huawei without GMS)?
- Does it introduce any signal that could store full URLs in the database, even temporarily? (Answer must be no — Stage 5 already pins `domainCanonical` to eTLD+1 at `WebEvent.init`, but the new path will need its own boundary test.)
- Does it conflict with users running a corporate or commercial VPN?
- What's the user-visible permission ask? Is the rationale screen honest about what we observe?
- What does it do under DoH / DoT / encrypted SNI? Coverage measured, not assumed.
- What's the plan if the user revokes the permission later?

## Out of scope for this page

- The `WebEvent` schema — defined in `:core:domain` (Stage 1) and now exercised by Stage 5's persistence path. The captured data shape is fixed: eTLD+1 (hashed + canonical), `isNewDomain` (derived from `DomainSeenChecker`), `domainStatus`, `webRiskScore`.
- The Q1/Q2/Q3 post-site question UI — Stage 5 ships only the `post_site_question=triggered` action-log marker; the Compose UI for the prompt lands in Stage 8 / 9. See [Real-time alert surface](Real-time-alert-surface).
- Domain seed-list sync — Stage 6 owns the download-only sync client; the 18 KZ seeds shipped in Stage 5 are in-APK constants until that lands.
