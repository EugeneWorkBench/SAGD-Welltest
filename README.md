# SAGD WellTest Mobile

An offline-first field data capture application for Steam-Assisted Gravity Drainage (SAGD) oil operations, built as two native clients — **iOS** (Swift + SwiftUI) and **Android** (Kotlin + Jetpack Compose) — backed by a shared Cloud Backend REST API.

Field operators travel to well pads in areas with unreliable cellular coverage (Athabasca, Cold Lake). This app lets them capture well tests, wellhead logs, subcool readings, and geotagged photo escalations entirely offline. All data is stored on-device and synchronized automatically to the cloud when connectivity returns.

---

## Features

- **Offline-first capture** — all saves complete locally with no network dependency; data persists across app restarts
- **Production & injection wellhead logs** — structured field forms tailored to each well type with per-field validation
- **Subcool estimator** — calculates subcool value from casing pressure and pump temperature via a bundled steam table, with a flashing-zone alert
- **QR code well identification** — scan a wellhead QR code to instantly surface that well's historical tests and open maintenance tasks
- **Geotagged photo escalations** — capture a defect photo, attach GPS coordinates, priority, and well association, and queue it for sync
- **Automatic cloud sync** — a background sync engine pushes all pending records oldest-first within 60 seconds of connectivity returning
- **Per-record sync state** — every record shows pending / synchronized / failed with a manual retry for failed records
- **Global offline indicator** — a banner appears within 5 seconds of connectivity loss

---

## Project Structure

```
SAGD App/
├── ios/          # Swift Package — SwiftUI client (iOS)
├── android/      # Gradle project — Jetpack Compose client (Android)
└── .kiro/specs/  # Spec: requirements, design, and task list
```

Both clients implement the same five-layer architecture. Dependencies point downward only; the domain layer is pure and has no knowledge of UI, persistence, or networking.

| Layer | iOS (`Sources/SAGDWellTest/`) | Android (`com.sagd.welltest.*`) |
|---|---|---|
| UI | SwiftUI screens + `@Observable` view models | Compose screens + `ViewModel` + `StateFlow` |
| Domain | Pure Swift structs/functions | Pure Kotlin data classes/functions |
| Repository | Protocol-based over GRDB | Interface-based over Room DAOs |
| Local Store | GRDB (SQLite) + blob file store | Room (SQLite) + blob file store |
| Sync Engine | `BGTaskScheduler` + `NWPathMonitor` | `WorkManager` + `NetworkCallback` |
| Integrations | AVFoundation / CoreLocation | CameraX + ML Kit / FusedLocationProvider |
| Network | URLSession REST client | HttpURLConnection REST client |

---

## Architecture Highlights

### Offline-first correctness
The local SQLite store is the on-device source of truth. Every save is a single transaction: success → record committed as `pending`; failure → transaction rolls back, in-form data retained.

### Per-record sync-state machine
```
pending → synchronized   (cloud acknowledges)
pending → failed         (5 consecutive failures)
failed  → pending        (operator manual retry)
```
Each syncable record (well test, wellhead log, subcool reading, escalation) embeds `SyncMetadata` carrying its state, retry count, and creation timestamp. Push ordering is strictly oldest-first by `createdAt`.

### Escalation photo storage
Photos are written to app-private storage as files, not as database BLOBs. The DB row is committed after the blob is on disk, so a crash never leaves a row pointing at a missing file. Sync pushes the escalation and photo together as `multipart/form-data`.

### Property-based testing
Twenty-four correctness properties cover the domain layer, sync engine, and repositories on both platforms. Each has a property-based test running a minimum of 100 iterations:
- iOS: SwiftCheck via `pbtArguments()` helper
- Android: kotest-property via `pbtConfig()` helper

---

## Build Requirements

### iOS
- macOS with Xcode 15+
- Swift 5.9+

```bash
cd ios
swift build
swift test
```

Dependencies (resolved automatically by SPM):
- [GRDB](https://github.com/groue/GRDB.swift) — SQLite local store
- [SwiftCheck](https://github.com/typelift/SwiftCheck) — property-based testing (test target only)

### Android
- JDK 17
- Android SDK (compileSdk 34, minSdk 26)
- Gradle 8.9

The Gradle wrapper JAR is not checked in. Generate it once before first build:

```bash
cd android
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
./gradlew test
```

> **Note:** This codebase was written and hand-reviewed but has not yet been compiled or run — no toolchain was available during development. First-build errors are expected and should be resolved on a Mac (iOS) or a machine with the Android SDK (Android).

---

## Cloud Backend

Both clients push to a shared REST API over HTTPS with bearer-token authentication.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/v1/well-tests` | Push a well test |
| `POST` | `/v1/wellhead-logs` | Push a production or injection log |
| `POST` | `/v1/subcool-readings` | Push a subcool reading |
| `POST` | `/v1/escalations` | Push escalation + photo (multipart) |
| `GET` | `/v1/wells/{wellId}` | Pull well reference data |
| `GET` | `/v1/wells/{wellId}/well-tests?order=desc` | Pull historical tests |
| `GET` | `/v1/wells/{wellId}/maintenance-tasks?status=open` | Pull open maintenance tasks |
| `GET` | `/v1/wells?updatedSince={ts}` | Pull incremental well updates |

Every push endpoint is idempotent on the client-generated record `id`. Success returns `{ "id", "remoteId", "status": "accepted" }`. HTTP `409`/`422` are non-retryable; `5xx` and timeouts are retryable and count toward the 5-attempt limit.

Configure the backend URL and bearer token via:
- **iOS:** `SAGDBackendBaseURL` and `SAGDBackendAuthToken` in `Info.plist` or the process environment
- **Android:** `AppConfig(baseUrl, tokenProvider)` in the composition root (`AppGraph.kt`)

---

## Known Cross-Platform Divergences

Three implementation differences to reconcile before a production release:

1. **Subcool estimate input type** — `SubcoolEstimator.estimate` takes `Double` on Android and `String` on iOS (Android added a String overload; align the signatures).
2. **Bundled steam table** — iOS ships 32 data points, Android ships 34. Unify to a single shared table.
3. **`FieldError` kinds** — iOS has a `.missingSelection` case; Android uses `.empty` for the same condition. Align to one name.

---

## Spec

The full requirements, design, and implementation task list are in `.kiro/specs/sagd-welltest-mobile/`.
