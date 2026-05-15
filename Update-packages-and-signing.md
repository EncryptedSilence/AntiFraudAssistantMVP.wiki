# Update packages and signing

**Language / Тіл / Язык:** English · [Русский](Update-packages-and-signing-RU) · [Қазақша](Update-packages-and-signing-KK)

---

> Stage status: **shipped — Stage 6.** Authoritative spec: §6.4 + §7. This page documents what actually landed in `:core:crypto` and `:core:sync`, what is held by acceptance tests, and what is still deferred.

## Why this is a separate subsystem

The pattern catalog has to be updatable without shipping a new APK every time a new fraud variant appears. At the same time, anything that the matcher reads at runtime is effectively privileged — a malicious pattern bundle could fabricate or suppress warnings. The two requirements together force a small but uncompromising design: download-only, signed, schema-validated, and locally curatable.

## Pinned decisions (from §6.4, §7, §24)

- **Download-only.** No background egress of user data. The sync client pulls from a single signed HTTPS source. Sync is user-toggled and OFF on a fresh install.
- **Single embedded public key.** One Ed25519 public key compiled into the APK at `res/raw/sync_public_key.bin`. Updates not signed by that key are rejected.
- **Schema validated.** The downloaded bundle parses through `BundleManifestJson` (Moshi reflective, with `init {}`-block invariants on `BundleManifest`) and then `PatternCatalogParser` (Stage 2). Any schema violation is rejected at parse time before the matcher sees it.
- **Checksum verified.** SHA-256 of every `data/*` entry, compared against the manifest. Separate from the signature.
- **Rollback semantics.** Rejected updates do not partially apply. The app keeps its previous catalog state. Stage 6 retains N=1 previous bundle on disk; activating a new bundle rotates `current` → `previous` and overwrites the older `previous` slot.
- **Two channels.** `stable` (signed HTTPS source) and `local` (user imports a file via SAF, validated identically; tagged `channel=local` regardless of the manifest's declared `source`).
- **Patterns cannot contain executable code.** §6.4. The Stage 2 typed model already makes this structurally impossible — `ScenarioPattern` carries no field that the matcher can interpret as code. Signing is a defence in depth, not the primary safety.

## What landed in Stage 6

### `.afpkg` bundle wire format

A bundle is a ZIP archive containing exactly three families of entries:

- **`manifest.json`** — canonical sorted-keys JSON declaring `version`, `schemaVersion`, `minAppVersion`, `source`, and `contents` (a list of `{ path, sha256 }` pairs covering every `data/*` entry). Parsed by `BundleManifestJson.parse` via Moshi reflective adapters. `BundleManifest.init {}` rejects blank `version`, `schemaVersion < 1`, `minAppVersion < 1`, empty `contents`, paths outside `data/`, paths containing `..`, and hash values not matching `sha256:<64-hex>`.
- **`signature`** — 64 raw bytes, the Ed25519 signature over `manifest.json`'s canonical bytes. Wrong-size signatures are a typed reader failure.
- **`data/<entries>`** — the payload. Each entry's SHA-256 hex digest is recorded in `manifest.contents`. Stage 6 ships pattern overlays here; future stages may add other categories.

`BundleArchiveReader.read(input)` extracts the three families into a `BundleArchive` value object. DoS caps: **256 KB per entry**, **1 MB total uncompressed**. The path allowlist rejects entries outside `manifest.json` / `signature` / `data/`, parent-directory escapes (`..`), and absolute paths. Every failure surfaces as `Result.failure(BundleArchiveError.*)` — the reader never throws.

### Canonical JSON

The byte representation the Ed25519 signature is computed over is the manifest's canonical form: sorted keys at every object level, no whitespace. Two semantically-equal manifests produce byte-identical canonical bytes; `parse(toCanonicalJson(m)) == m` round-trips. The serializer is hand-rolled (`BundleManifestJson.toCanonicalJson`) — Moshi's reflective writer does not guarantee key order.

### Verifier pipeline (the four §7.4 checks)

`BundleVerifier.verify(archive, appVersionCode)` runs in order and returns on the first failure (`Result.failure(VerificationErrorException)`). The four sealed-class failure variants live in `VerificationError`:

1. **Signature** — Ed25519 over the canonical-JSON manifest, verified against the embedded public key. `BadSignature` on mismatch, tampering, or wrong-length key.
2. **Per-file SHA-256** — every `data/*` entry's bytes hashed and compared with `manifest.contents`. `BadChecksum(path)` on the first mismatch.
3. **Schema version** — `manifest.schemaVersion` must equal `SupportedSchemaVersion.CURRENT` (= 1). `UnsupportedSchemaVersion(version)` otherwise.
4. **Min app version** — `manifest.minAppVersion <= appVersionCode`. `AppTooOld(required, current)` otherwise.

Verification is **all-or-nothing**: a single failing entry rejects the whole bundle. The previously-active bundle (if any) keeps serving until the next successful verify-activate cycle.

### Embedded public key

A single 32-byte Ed25519 public key is compiled into the APK at `res/raw/sync_public_key.bin`. `EmbeddedPublicKey.load(context)` reads the bytes via `R.raw.sync_public_key`. Stage 6 ships a placeholder of 32 zero bytes; the real keypair is generated via the developer-side `tools/sync-keygen.md` procedure and overwrites the placeholder before the first signed release. Rotation requires a new APK with a new embedded key — there is no in-band rotation envelope in the MVP.

### Atomic bundle store (`current` / `previous`, N=1)

`BundleStore` persists verified bundles to `filesDir/sync/current/` via a staging-and-rename pattern with `fsync` on every byte. Activating a new bundle:

1. Writes payload + manifest + signature into `filesDir/sync/staging/` and `fsync`-es each.
2. Renames `filesDir/sync/current/` to `filesDir/sync/previous/` (overwriting any existing `previous/` — N=1 retention).
3. Renames `filesDir/sync/staging/` to `filesDir/sync/current/`.

The store never leaves a half-formed `current/` on disk. `rollback()` swaps `current ↔ previous` atomically when both exist; it fails with `BundleStoreError.NoPreviousBundle` when `previous` is absent. `wipe()` removes the entire `sync/` directory and is idempotent.

`Repositories.wipeAll(bundleStore = ...)` is the §23 #20 "delete all data" call — it now also clears the synced bundle store. The wiring goes through a nested `BundleStoreLike` interface so `:core:database` does not gain a compile-time dependency on `:core:sync`.

### Channels

- **`stable`** — the single HTTPS endpoint the MVP fetches signed bundles from. Implemented by `HttpUrlConnectionSyncDownloader`: `HttpURLConnection` (no OkHttp / Retrofit / Volley), 5 s connect / 10 s read timeouts, 1 MB body cap, zero redirect follow, no cookies. Typed failure modes: `Http(code)`, `Timeout`, `BodyTooLarge`, `Network`.
- **`local`** — user-imported `.afpkg` via SAF. `LocalBundleImporter` runs the same verifier pipeline as the HTTPS path and tags every successful import with `setting=local_bundle_imported`, `channel=local`, regardless of the manifest's declared `source` field.

### Defaults and the §23 #4 zero-egress guarantee

`SyncSettings.enabled` is `false` on a fresh install. `SyncOrchestrator.runOnce(channelUrl)` returns `SyncOutcome.Disabled` before the downloader is constructed when the toggle is off — the default install never opens a socket, held by construction not by a runtime check.

Pinned by Stage 6 acceptance tests:

- `Acceptance4ZeroEgressDefaultTest` (Robolectric, real `SyncOrchestrator` + throwing-downloader stub; default settings make the stub unreachable).
- `Acceptance1AirplaneModeUnchangedTest` (fresh-install defaults are `enabled=false / lastSyncAt=null / lastSyncResult=null`; toggling the switch on does not itself fire a network call).
- `Acceptance2NoTelemetrySdkTest` (JVM source-tree scan + merged-manifest scan: `INTERNET` is declared exclusively by `:core:sync`, and no production source contains a literal for Firebase, Crashlytics, Bugsnag, Sentry, Mixpanel, Amplitude, Datadog, Segment, "Google Analytics", `GoogleAnalytics`, or `androidx.tracing`).

### Pattern overlay

`SeedPatternLoader.load(syncedPatternsDir = null)` keeps the existing `object` singleton with an optional parameter. When the directory is passed and contains `*.json` files, those replace the in-APK seeds; otherwise the in-APK catalog is loaded. All existing callers continue to compile with `load()`. The overlay file format accepts either a single-pattern object or a JSON array — the loader detects the shape by leading `[` and dispatches to `PatternCatalogParser.listFromJson` or `.fromJson` accordingly.

### Action-log boundary

Sync action-log entries carry **only** step labels (`sync_completed`, `sync_failed`, `local_bundle_imported`) and structured key/value pairs from an allowlisted set. The boundary test (`SyncActionLogBoundaryTest`) pins a forbidden-key set (`url`, `domain`, `host`, `ip`, `exception`, `message`, `cause`, `stacktrace`, `code`, `body`) and asserts that no entry value contains URL / host / port substrings — a network failure logs `sync_failed step=download`, never the URL or the exception message.

### `:app` integration

- Sync toggle row on the §17.1 Home screen (default off, Stage 8 surfaces this in the permission/battery/sync status row).
- Last-synced timestamp + manifest `createdAt` / `source` rendered on the §17.4 References screen (Stage 8).
- "Sync now" button — enabled only when the toggle is on.
- "Import local bundle…" button driven by `ActivityResultContracts.OpenDocument`.
- §17.3 Patterns screen tags each pattern with a `SEED` (in-APK) or `BUNDLE` (from the activated `filesDir/sync/current/patterns/` overlay) badge — Stage 8 lands the coarse origin indicator while finer-grained per-pattern signature status stays deferred (see *Deferred* below).

The merged manifest contains exactly one `INTERNET` declaration (sourced from `:core:sync`).

## Stage 2 already locked in

- `:core:patterns` parses bundles via Moshi reflective adapters with `init {}`-block invariants — runtime JSON Schema is not a dependency.
- The parser rejects unknown operators, unsupported event types, malformed JSON, and missing required fields. See [Pattern engine](Pattern-engine).
- In-APK seed patterns are trusted as part of the signed APK; signature verification is a no-op on them.

## Permissions

- **`INTERNET`** — declared exclusively in `:core:sync`'s manifest (pinned by `Acceptance2NoTelemetrySdkTest`).
- No `ACCESS_NETWORK_STATE`, no `READ_PHONE_STATE` for sync purposes.
- No foreground service for sync — Stage 6 wires user-triggered "Sync now" / "Import local bundle…" only.

## What stays the same

- The privacy model (§2.1 hard rules) is unchanged. Stage 6 introduces the `INTERNET` permission, but the default install never opens a socket.
- The data model (§16 entities) is unchanged. Synced bundles live on `filesDir/sync/current/` outside the encrypted Room database. The bundle is signed and publicly distributed, so the on-device copy is treated as a public artifact and is not encrypted.
- The pattern catalog shape (§6 + Appendix A) is unchanged. `SeedPatternLoader` reads the same `ScenarioPattern` JSON from disk that it previously read from APK resources.

## Deferred to later stages / post-MVP

- **`beta` and `enterprise` channels.** §7.5 reserves both names. Stage 6 ships only `stable` and `local`.
- **PKI / key rotation.** A second signing key, an in-band rotation envelope, or cross-key signatures. MVP path is: ship a new APK with a new embedded key.
- **N > 1 rollback.** Stage 6 retains exactly one previous bundle. A larger history would require an explicit retention policy and per-bundle metadata; not justified at MVP scope.
- **Differential / incremental updates.** Each bundle is a full snapshot. Patch / delta bundles are not in scope.
- **Scheduled / background sync.** A `WorkManager` periodic job, network-conditioned triggers, exponential backoff on failure. Stage 6 wires user-triggered actions only.
- **Restart-on-boot.** Not relevant while sync is user-triggered.
- **`signatureStatus` field on `ScenarioPattern`.** §6.2 reserves the field. Stage 8 ships a coarse `SEED` / `BUNDLE` source badge on the §17.3 Patterns screen (detected via the `filesDir/sync/current/patterns/*.json` overlay), which gives the user the *origin* signal in the UI. A finer-grained per-pattern `signatureStatus` (signed / unsigned / failed-verification) waits on a future bundle revision since Stage 6's `BundleVerifier` is already all-or-nothing — a bundle that doesn't verify is rejected entirely, so every pattern reaching the matcher is implicitly signed.
- **Update categories beyond patterns.** `data/` is reserved for future asset categories (e.g., domain reference data, SMS template catalog); Stage 6 ships only pattern overlays.

## Out of scope for this page

- The lookalike-domain Levenshtein detector (Stage 5). It uses a separate static reference list, not the pattern catalog; future stages may move it under the bundle umbrella.
- The export pipeline (Stage 7). Export and update are independent surfaces.
- Real-time sync of trusted/suspicious phone numbers — this is the user's local list and never round-trips remotely.
