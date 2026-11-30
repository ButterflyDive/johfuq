> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# AppleSyncKit ![](https://img.shields.io/badge/Swift-6-f05138) ![](https://img.shields.io/badge/macOS-14%2B-blue)

[![Swift Package Manager](https://img.shields.io/badge/SPM-compatible-brightgreen)](https://swift.org/package-manager/)

**English** | [简体中文](README.zh-CN.md)

A generic, entity-agnostic Swift library for two-way sync against a Cloudflare D1 Worker. It provides a last-write-wins sync algorithm with AES-GCM encryption, batched HTTP transport, and local SQLite persistence — built to be embedded by consuming CLIs that supply their own record types.

## Architecture

The library ships with no built-in entity types or JSON schema. Consuming projects pass in their own `Codable` types through `WritableKeyPath`s and refer to entities by name string. Dependencies point inward, and there is no composition root — wiring is left to the consuming CLI.

```
SyncCoordinator (deep bidirectional sync orchestrator)
    ↓
LocalSyncSource (unified storage adapter seam: SnapshotSyncSource / FlaggedSyncSource)
    ↓
D1SyncClient (HTTP transport, actor) / SyncRemoteClient
    ↑
ConfigStore / SyncStateJournal (atomic sync-state.json)    EncryptionService (AES-GCM, actor)
    ↑
SQLiteSyncStore (local DB)
```

### Sync Architecture

The coordinator exposes a single sync pipeline that works over any `LocalSyncSource`:

- **`SyncCoordinator`** — Handles cross-process locking (`flock`), runs push/pull, and checkpoints state atomically through `SyncStateJournal` into `sync-state.json`.
- **`SnapshotSyncSource`** — Built for EventKit/macOS. Diffs the current state against recorded snapshots, masking volatile keys.
- **`FlaggedSyncSource`** — Built for SQLite/Linux. Pushes items marked `is_local_only`, handles soft deletions, and persists remote updates.

## Modules

| Module | Purpose |
|---|---|
| **Engine** | `SyncCoordinator` orchestrator and `LocalSyncSource` storage adapter seam |
| **Network** | `actor`-based HTTP client for the D1 Worker (`SyncRemoteClient`); batch size 500 |
| **Crypto** | AES-GCM encryption of `Codable` payloads with `recordId\|modifiedDate` AAD binding |
| **Models** | Value types: `SyncEntityState`, `SyncResults`, `SyncMapping`, `SyncTimestamp`, `DateFormatting` |
| **DTO** | Internal wire types (`RawJSON`, `JSONValue` preserve server bytes without `AnyCodable`) |
| **Errors** | `SyncError` enum; `SyncNotFound` protocol for cross-module "not-found" recognition |
| **Persistence** | Atomic state persistence (`SyncStateJournal`), `flock` locking, mode 0o600 writes |
| **SQLite** | Generic row helpers for local sync; `Connection: @unchecked Sendable` extension |

### Consumers

| CLI | Entities | Repository |
|---|---|---|
| [note](https://github.com/FradSer/note) | Apple Notes (notes, folders) | `git@github.com:FradSer/note.git` |
| [event](https://github.com/FradSer/event) | Apple Reminders & Calendar (reminders, calendar events, lists) | `git@github.com:FradSer/event.git` |

Both CLIs consume the Swift library through `AppleSyncKit` and target the shared
[canonical Worker](worker/). Because the Worker is entity-agnostic — the table set is
determined by the `ENTITIES` wrangler var — the recommended setup is **one
Worker and one D1 serving all five tables**, with both CLIs pointed at the same
URL and token (encryption keys stay independent). Single-entity deployments
are still supported.

## Installation

Add the following to your `Package.swift`:

```swift
dependencies: [
  .package(url: "https://github.com/FradSer/apple-sync-kit.git", from: "0.5.0"),
],
targets: [
  .target(
    name: "YourCLI",
    dependencies: [.product(name: "AppleSyncKit", package: "apple-sync-kit")]
  ),
]
```

## Configuration

Config resolves env-first, then `~/.config/<namespace>/config.json`. Environment keys are prefixed per consuming project:

| Env Var | Purpose |
|---|---|
| `<PREFIX>_SYNC_API_URL` | D1 Worker URL (must be HTTPS) |
| `<PREFIX>_SYNC_API_TOKEN` | Bearer token for the Worker |
| `<PREFIX>_SYNC_DEVICE_ID` | Unique device identifier |
| `<PREFIX>_SYNC_ENCRYPTION_KEY` | Base64 32-byte key (`openssl rand -base64 32`) |

Export the encryption key on every device that participates in sync.

## Development

**Requirements:** Swift 6.2+, macOS 14+

```bash
# Build
swift build

# Test
swift test

# Single test
swift test --filter EncryptionServiceTests/testEncryptDecryptRoundTrip

# Format (in place)
swift format --in-place --recursive Sources Tests

# Lint
swift format lint --strict --recursive Sources Tests
```

The formatter is Apple `swift-format` (the bundled `swift format` subcommand), configured via `.swift-format` (2-space indent, 100-column lines). This is not SwiftLint.

### Concurrency Model

Swift 6 strict concurrency. Every type crossing a concurrency boundary is `Sendable`. Stateful services (`EncryptionService`, `D1SyncClient`) are `actor`s. The `Connection: @retroactive @unchecked Sendable` extension in `SQLite/Connection+Sendable.swift` is intentional and must live only there — consuming projects import it and must not redeclare it.

## License

MIT


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
