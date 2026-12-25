# FirmwareDownload Plugin Specification

## Overview

The **FirmwareDownload** plugin (`org.rdk.FirmwareDownload`, API version 1.0.0) is a Thunder (WPEFramework)
plugin that exposes firmware-search and firmware-download status to JSON-RPC and COM-RPC clients on
RDK devices. It lets a client trigger a search for new firmware on a remote server (for example xconf),
query the progress, state, failure reason and downloaded-image details of a download, and receive an
asynchronous `onFirmwareAvailable` event when a search completes.

This spec covers the whole plugin in this repository: the plugin shell (`FirmwareDownload`), the
out-of-process implementation (`FirmwareDownloadImplementation`), module/build/config glue, and the
`Exchange::IFirmwareDownload` contract defined in `entservices-apis`.

## Description

The plugin follows the standard RDK two-library Thunder layout:

- `FirmwareDownload` is the thin in-process plugin. It owns the lifecycle (`Initialize` / `Deinitialize`),
  acquires the implementation through `IShell::Root<Exchange::IFirmwareDownload>`, wires the generated
  JSON-RPC glue (`Exchange::JFirmwareDownload`), and forwards implementation notifications to JSON-RPC
  subscribers.
- `FirmwareDownloadImplementation` implements `Exchange::IFirmwareDownload`. It is intended to run out of
  process (`root.mode`, default supplied by `PLUGIN_FIRMWAREDOWNLOAD_MODE`), keeps the list of registered
  notification sinks, and dispatches events asynchronously on the Thunder worker pool.

The implementation was created as the integration skeleton for the platform firmware-download logic.
As of this revision the notification registry and event dispatch path are fully implemented; the five
query/action methods are **stubs** that return `Core::ERROR_NONE` without touching their output
parameters (see [Open Queries](#open-queries)). The requirements below specify the **intended**
behaviour from the API reference, and flag the stub gap explicitly.

Reference API documentation: `entservices-apis/docs/apis/FirmwareDownload.md`.

## Requirements

### Functional

| ID | Requirement |
|----|-------------|
| REQ-F-01 | The plugin MUST register under callsign `org.rdk.FirmwareDownload` and MUST expose the `Exchange::IFirmwareDownload` interface (ID `ID_FIRMWARE_DOWNLOAD`) over JSON-RPC and COM-RPC. |
| REQ-F-02 | `Initialize` MUST acquire the implementation via `Root<Exchange::IFirmwareDownload>("FirmwareDownloadImplementation", 5000 ms)`, register the notification sink on both the shell and the implementation, and register the JSON-RPC methods. It MUST return an empty string on success. |
| REQ-F-03 | If the implementation cannot be instantiated, `Initialize` MUST return the message `FirmwareDownload plugin could not be initialised` and MUST NOT register JSON-RPC methods or notifications on the implementation. |
| REQ-F-04 | `Deinitialize` MUST unregister the notification sinks and JSON-RPC methods, release the implementation, terminate the out-of-process connection if one exists, release the shell and reset `_connectionId` and `_service`. |
| REQ-F-05 | `searchFirmware` MUST start an asynchronous search against the remote firmware server, return `ERROR_NONE` immediately with a `null` result, and report the outcome later via `onFirmwareAvailable`. |
| REQ-F-06 | `getDownloadedFirmwareInfo` MUST return `currentFWVersion`, `downloadedFWVersion`, `downloadedFWLocation` (strings) and `isRebootDeferred` (bool). |
| REQ-F-07 | `getFirmwareDownloadPercent` MUST return `downloadPercent` as an unsigned integer in the range 0-100. |
| REQ-F-08 | `getDownloadState` MUST return `downloadState` as a string describing the current phase of the download (for example `InProgress`). |
| REQ-F-09 | `getDownloadFailureReason` MUST return `failureReason` as a string describing the last download failure (for example `NetworkError`). |
| REQ-F-10 | `Register` MUST add a notification sink once only (duplicates are ignored without error), taking a reference with `AddRef`. |
| REQ-F-11 | `Unregister` MUST remove a previously registered sink and `Release` it; it MUST return `ERROR_GENERAL` when the sink is not registered. |
| REQ-F-12 | `OnFirmwareAvailable` MUST be delivered asynchronously (not on the caller thread) to every registered sink with `searchStatus` (int), `serverResponse` (string), `firmwareAvailable` (bool), `firmwareVersion` (string) and `rebootImmediately` (bool), in registration order. |
| REQ-F-13 | The plugin MUST forward `OnFirmwareAvailable` to JSON-RPC subscribers as the `onFirmwareAvailable` event with the same five parameters. |
| REQ-F-14 | An unknown `Event` value passed to the dispatcher MUST be logged as a warning and MUST NOT invoke any sink. |
| REQ-F-15 | When the out-of-process connection dies (`RPC::IRemoteConnection::INotification::Deactivated` with the plugin's `_connectionId`), the plugin MUST submit an `IShell::DEACTIVATED` / `FAILURE` job so Thunder deactivates the plugin. Deactivation of unrelated connections MUST be ignored. |
| REQ-F-16 | The plugin MUST be configured with `autostart = false` and precondition `Platform`. |
| REQ-F-17 | `Information()` MUST return an empty string. |

### Non-Functional

| ID | Requirement |
|----|-------------|
| REQ-NF-01 | The notification list MUST be guarded by `_adminLock` for every read and write. |
| REQ-NF-02 | `Initialize` MUST NOT block for more than 5000 ms waiting for the implementation process. |
| REQ-NF-03 | Event dispatch MUST NOT run on the caller's thread; it MUST use `Core::IWorkerPool` so a slow client cannot stall the producer. |
| REQ-NF-04 | The plugin MUST NOT leak references: every `AddRef` taken by `Register` and by `Job` construction MUST be balanced by `Release` (`Unregister`, `Job` destructor). |
| REQ-NF-05 | Copy construction and assignment of `FirmwareDownload`, `FirmwareDownloadImplementation`, `Notification` and `Job` MUST be disabled. |
| REQ-NF-06 | The plugin MUST build with C++11 (`CXX_STANDARD 11`) against both Thunder R2/R3 and R4 (`USE_THUNDER_R4`). |

### Scenarios

#### Scenario: Initialize succeeds
- **WHEN** Thunder calls `Initialize` and `Root<IFirmwareDownload>` returns a valid object
- **THEN** the notification sink SHALL be registered on the shell and on the implementation
- **THEN** `JFirmwareDownload::Register` SHALL be invoked
- **THEN** `Initialize` SHALL return an empty string

#### Scenario: Initialize fails to create implementation
- **WHEN** `Root<IFirmwareDownload>` returns `nullptr`
- **THEN** `Initialize` SHALL return `FirmwareDownload plugin could not be initialised`
- **THEN** no JSON-RPC methods SHALL be registered

#### Scenario: Deinitialize with a live implementation and remote connection
- **WHEN** `Deinitialize` is called after a successful `Initialize` and `RemoteConnection(_connectionId)` returns a connection
- **THEN** the sink SHALL be unregistered from shell and implementation, JSON-RPC methods unregistered
- **THEN** `connection->Terminate()` SHALL be called and the connection released
- **THEN** the shell reference SHALL be released and `_service` set to `nullptr`

#### Scenario: Deinitialize when Terminate throws
- **WHEN** `connection->Terminate()` throws `std::exception`
- **THEN** the exception SHALL be caught and logged at warning level, the connection SHALL still be released and deinitialisation SHALL complete

#### Scenario: Deinitialize with no implementation
- **WHEN** `Initialize` failed (implementation is `nullptr`) and `Deinitialize` is called
- **THEN** the implementation-related teardown SHALL be skipped, the shell SHALL be released and `_service` set to `nullptr`

#### Scenario: Register new sink
- **WHEN** `Register(sink)` is called with a sink that is not yet registered
- **THEN** the sink SHALL be appended to the list, `AddRef` called once, and `ERROR_NONE` returned

#### Scenario: Register duplicate sink
- **WHEN** `Register(sink)` is called twice with the same sink
- **THEN** the list SHALL contain the sink once, `AddRef` SHALL be called once, an error SHALL be logged, and `ERROR_NONE` SHALL be returned

#### Scenario: Unregister registered sink
- **WHEN** `Unregister(sink)` is called for a registered sink
- **THEN** the sink SHALL be released and removed and `ERROR_NONE` returned

#### Scenario: Unregister unknown sink
- **WHEN** `Unregister(sink)` is called for a sink that was never registered
- **THEN** `ERROR_GENERAL` SHALL be returned and no `Release` SHALL occur

#### Scenario: Firmware-available event reaches all sinks
- **WHEN** `OnFirmwareAvailable(0, "ok", true, "1.1.0", false)` is called with two registered sinks
- **THEN** a worker-pool job SHALL be queued
- **THEN** each sink SHALL receive `OnFirmwareAvailable(0, "ok", true, "1.1.0", false)` exactly once

#### Scenario: Firmware-available event with no sinks
- **WHEN** `OnFirmwareAvailable` is called with no registered sinks
- **THEN** the job SHALL complete without error

#### Scenario: Unknown event
- **WHEN** `Dispatch` is called with an `Event` value other than `FIRMWAREDOWNLOAD_EVT_ONFIRMWAREAVAILABLE`
- **THEN** a warning SHALL be logged and no sink SHALL be called

#### Scenario: Event is forwarded to JSON-RPC
- **WHEN** the plugin's `Notification::OnFirmwareAvailable` receives an event
- **THEN** `JFirmwareDownload::Event::OnFirmwareAvailable` SHALL be called with the same five arguments

#### Scenario: Remote connection deactivated (matching id)
- **WHEN** `Deactivated(connection)` is called and `connection->Id() == _connectionId`
- **THEN** a `DEACTIVATED`/`FAILURE` shell job SHALL be submitted to the worker pool

#### Scenario: Remote connection deactivated (other id)
- **WHEN** `Deactivated(connection)` is called and `connection->Id() != _connectionId`
- **THEN** no job SHALL be submitted

#### Scenario: searchFirmware (target behaviour)
- **WHEN** a client calls `org.rdk.FirmwareDownload.searchFirmware`
- **THEN** the call SHALL return `null` with `ERROR_NONE` immediately and `onFirmwareAvailable` SHALL fire when the search completes

#### Scenario: Query methods (target behaviour)
- **WHEN** a client calls `getDownloadState`, `getDownloadFailureReason`, `getFirmwareDownloadPercent` or `getDownloadedFirmwareInfo`
- **THEN** the result object SHALL contain the fields listed in External Interfaces, populated from the download engine

## Architecture / Design

### Component diagram

```
 JSON-RPC / COM-RPC client
          │
          ▼
 ┌──────────────────────────┐        Thunder process (WPEFramework)
 │  FirmwareDownload        │  plugin/FirmwareDownload.{h,cpp}
 │  (IPlugin + JSONRPC)     │
 │  ┌────────────────────┐  │
 │  │ Notification sink  │◄─┼───────────────┐ OnFirmwareAvailable
 │  └────────────────────┘  │               │
 └────────────┬─────────────┘               │
              │ Root<IFirmwareDownload>     │   (COM-RPC, out-of-process)
              ▼                             │
 ┌──────────────────────────────────────────┴──┐
 │ FirmwareDownloadImplementation              │ plugin/FirmwareDownloadImplementation.{h,cpp}
 │  - _adminLock : CriticalSection             │
 │  - _firmwareDownloadNotification : list     │
 │  - Job ──► Core::IWorkerPool                │
 └──────────────────────────┬──────────────────┘
                            ▼
              (platform firmware download engine — not yet integrated)
```

### Key components

| Component | File | Responsibility |
|-----------|------|----------------|
| `FirmwareDownload` | `plugin/FirmwareDownload.h`, `plugin/FirmwareDownload.cpp` | Plugin lifecycle, JSON-RPC wiring, connection-loss handling |
| `FirmwareDownload::Notification` | `plugin/FirmwareDownload.h` | Bridges `IFirmwareDownload::INotification` and `RPC::IRemoteConnection::INotification` to the plugin |
| `FirmwareDownloadImplementation` | `plugin/FirmwareDownloadImplementation.h`, `plugin/FirmwareDownloadImplementation.cpp` | `IFirmwareDownload` implementation, sink registry, async dispatch |
| `FirmwareDownloadImplementation::Job` | `plugin/FirmwareDownloadImplementation.h` | `Core::IDispatch` wrapper carrying an event and its parameters to the worker pool; holds a reference on the implementation for its lifetime |
| Module | `plugin/Module.h`, `plugin/Module.cpp` | `MODULE_NAME` (`Plugin_FirmwareDownload`) and `MODULE_NAME_DECLARATION(BUILD_REFERENCE)` |
| Helpers | `UtilsLogging.h`, `UtilsJsonRpc.h` (from the `${NAMESPACE}Helpers` package, linked in `plugin/CMakeLists.txt`) | Logging macros (`LOGINFO`, `LOGERR`, `LOGWARN`) and JSON-RPC helpers used by both libraries |
| Build / config | `plugin/CMakeLists.txt`, `plugin/FirmwareDownload.conf.in`, `plugin/FirmwareDownload.config` | Two shared libraries, install paths, Thunder config |

### Event flow

```
 engine ──► Impl::OnFirmwareAvailable(...)
              │  pack JsonObject
              ▼
        dispatchEvent ──► WorkerPool.Submit(Job)
                                │ (worker thread)
                                ▼
                         Impl::Dispatch(event, params)
                                │  lock _adminLock
                                ▼
                   for each sink: sink->OnFirmwareAvailable(...)
                                │
                  plugin Notification ──► JFirmwareDownload::Event::OnFirmwareAvailable ──► subscribers
```

### Threading and ownership

- API calls run on Thunder JSON-RPC/COM-RPC threads; events run on worker-pool threads.
- `_adminLock` guards the sink list; `Dispatch` holds the lock while invoking sinks.
- `Job` takes `AddRef` on the implementation in its constructor and `Release` in its destructor, so
  the implementation outlives any queued event.
- `_instance` (static) records the current implementation instance; it is set in the constructor and
  cleared in the destructor.

## External Interfaces

Interface: `Exchange::IFirmwareDownload` (`entservices-apis/apis/FirmwareDownload/IFirmwareDownload.h`),
`@json 1.0.0`. All methods return `Core::hresult`. JSON-RPC method names are prefixed with the callsign
`org.rdk.FirmwareDownload.`.

| JSON-RPC method | C++ method | Parameters | Result (type) | Events |
|-----------------|-----------|------------|---------------|--------|
| `getDownloadedFirmwareInfo` | `GetDownloadedFirmwareInfo` | none | `currentFWVersion` (string), `downloadedFWVersion` (string), `downloadedFWLocation` (string), `isRebootDeferred` (bool) | none |
| `getFirmwareDownloadPercent` | `GetFirmwareDownloadPercent` | none | `downloadPercent` (uint32, 0-100) | none |
| `searchFirmware` | `SearchFirmware` | none | `null` | `onFirmwareAvailable` (async) |
| `getDownloadState` | `GetDownloadState` | none | `downloadState` (string) | none |
| `getDownloadFailureReason` | `GetDownloadFailureReason` | none | `failureReason` (string) | none |
| (COM-RPC only) | `Register` / `Unregister` | `INotification*` | none | n/a |

### Notification: `onFirmwareAvailable`

| Parameter | Type | Description |
|-----------|------|-------------|
| `searchStatus` | int | Status of the firmware search operation (`0` in the reference example denotes success) |
| `serverResponse` | string | Response message from the server |
| `firmwareAvailable` | bool | Whether new firmware is available |
| `firmwareVersion` | string | Version of the available firmware |
| `rebootImmediately` | bool | Whether an immediate reboot is required |

### Examples

Request / response (all query methods follow this pattern):

```json
{ "jsonrpc": "2.0", "id": 3, "method": "org.rdk.FirmwareDownload.getFirmwareDownloadPercent" }
{ "jsonrpc": "2.0", "id": 3, "result": { "downloadPercent": 75 } }
```

```json
{ "jsonrpc": "2.0", "id": 2, "method": "org.rdk.FirmwareDownload.getDownloadedFirmwareInfo" }
{ "jsonrpc": "2.0", "id": 2, "result": { "currentFWVersion": "1.0.0", "downloadedFWVersion": "1.1.0",
  "downloadedFWLocation": "/path/to/downloaded/firmware", "isRebootDeferred": true } }
```

```json
{ "jsonrpc": "2.0", "id": 4, "method": "org.rdk.FirmwareDownload.searchFirmware" }
{ "jsonrpc": "2.0", "id": 4, "result": null }
```

Event:

```json
{ "jsonrpc": "2.0", "method": "org.rdk.FirmwareDownload.onFirmwareAvailable",
  "params": { "searchStatus": 0, "serverResponse": "Firmware search completed successfully.",
              "firmwareAvailable": true, "firmwareVersion": "1.0.0", "rebootImmediately": false } }
```

### Configuration

| Name | Value | Source |
|------|-------|--------|
| `callsign` | `org.rdk.FirmwareDownload` | `plugin/FirmwareDownload.conf.in` |
| `autostart` | `false` | `plugin/FirmwareDownload.conf.in` |
| `precondition` | `Platform` | `plugin/FirmwareDownload.conf.in` |
| `startuporder` | `PLUGIN_FIRMWAREDOWNLOAD_STARTUPORDER` | `plugin/FirmwareDownload.conf.in` |
| `root.mode` | `PLUGIN_FIRMWAREDOWNLOAD_MODE` | `plugin/FirmwareDownload.conf.in` |
| `root.locator` | `libWPEFrameworkFirmwareDownloadImplementation.so` | `plugin/FirmwareDownload.conf.in` |

## Performance

- Initialisation MUST complete within the 5000 ms `Root<>` timeout (REQ-NF-02); the plugin fails
  initialisation rather than blocking longer.
- Event dispatch latency, from `OnFirmwareAvailable` to the sink callback on an idle worker pool,
  SHOULD be below 100 ms; the path performs only a JsonObject copy and a list walk.
- Memory: the plugin holds one `JsonObject` copy per queued event and one list node per sink; it
  MUST NOT grow unbounded while no events are fired.
- A future L1 test SHOULD measure dispatch time for 1, 10 and 100 sinks as a benchmark; results are
  not yet recorded (see Open Queries).

## Security

- Access to JSON-RPC is governed by Thunder's security agent; the plugin MUST NOT disable it and
  builds that define `DISABLE_SECURITY_TOKEN` are for development only.
- Threat: a malicious or crashing COM-RPC client holding a registered sink. Mitigation: sinks are
  reference counted and removed on `Unregister`; Thunder notifies connection loss.
- Threat: unauthenticated callers triggering repeated `searchFirmware` (server load / DoS). The
  implementation MUST rate-limit or coalesce concurrent searches when it is implemented.
- `downloadedFWLocation` discloses a filesystem path; it is intended for authorised system clients
  only and MUST NOT be exposed to untrusted applications without a permission check.
- Firmware images MUST be integrity-verified (signature or hash) and fetched over TLS by the
  download engine before being reported as downloaded; this is a requirement on the future engine.
- `serverResponse` is passed through unvalidated from the remote server; clients MUST treat it as
  untrusted text.
- Static analysis (Coverity) and FOSSID scans run in CI (`.github/workflows`) and MUST pass.

## Versioning & Compatibility

- API version: **1.0.0**, declared by `API_VERSION_NUMBER_MAJOR/MINOR/PATCH` in `plugin/FirmwareDownload.cpp`
  and by `@json 1.0.0` in `IFirmwareDownload.h`. The scheme is semver: a major bump for breaking
  JSON-RPC changes, minor for backward-compatible additions, patch for fixes.
- Backward compatibility: existing method names, parameter names and result field names MUST NOT change
  within a major version. New events or methods MAY be added in a minor version.
- Release/package version follows `CHANGELOG.md` (currently 1.0.x) and is independent of the API version.
- The plugin is built against the `entservices-apis` tag referenced by CI; the interface ID
  `ID_FIRMWARE_DOWNLOAD` (0x460 from `ID_ENTOS_OFFSET`) and notification ID `+1` MUST remain stable.
- Migration: when stubs are replaced by a real engine, behaviour changes only from "no result data"
  to "populated results"; no JSON-RPC schema change is needed. Thunder R4 compatibility is kept via
  the `USE_THUNDER_R4` branch in `Job::Create`.

## Conformance Testing & Validation

There are currently **no unit tests** for this plugin (no `Tests/` directory, and none in
`entservices-testframework`). The scenarios in [Requirements](#scenarios) are the conformance
suite to implement as L1 tests (GoogleTest / gMock with the Thunder mocks) in
`entservices-testframework/Tests/L1Tests`, run via its `l1tests.cmake` and built with
`gcc-with-coverage.cmake`.

### Planned L1 test cases

| Test | Covers |
|------|--------|
| `Initialize_Success` / `Initialize_RootFails` | REQ-F-02, REQ-F-03 |
| `Deinitialize_WithConnection` / `_TerminateThrows` / `_NoImplementation` | REQ-F-04 |
| `Deactivated_MatchingId` / `_OtherId` | REQ-F-15 |
| `Information_Empty` | REQ-F-17 |
| `Notification_ForwardsToJsonRpc` | REQ-F-13 |
| `Register_New` / `Register_Duplicate` | REQ-F-10 |
| `Unregister_Known` / `Unregister_Unknown` | REQ-F-11 |
| `OnFirmwareAvailable_MultipleSinks` / `_NoSinks` | REQ-F-12 |
| `Dispatch_UnknownEvent` | REQ-F-14 |
| `Job_HoldsAndReleasesReference` | REQ-NF-04 |
| `GetDownloadState` / `GetDownloadFailureReason` / `GetFirmwareDownloadPercent` / `GetDownloadedFirmwareInfo` / `SearchFirmware` return `ERROR_NONE` | REQ-F-05 to REQ-F-09 (current stub contract) |
| `Constructor_Destructor_Instance` | `_instance` lifecycle |

### Validation criteria

- Target line coverage of `plugin/*.cpp` of at least 90% as reported by the coverage build
  (`gcc-with-coverage.cmake`, lcov/gcov); all test results reported by CI.
- All tests MUST pass in the `native_full_build` and L1 CI workflows before merge.
- Run locally: configure the testframework with `-DCMAKE_TOOLCHAIN_FILE=gcc-with-coverage.cmake`,
  build, run `ctest`, then generate the coverage report with `lcov --capture` and `genhtml`.
- Spec-to-code traceability is validated with the `openspec-coverage` skill; see
  `spec_coverage.md` (repository root) for the latest report.

## Covered Code

- plugin/FirmwareDownload.cpp:
    - FirmwareDownload::FirmwareDownload
    - FirmwareDownload::~FirmwareDownload
    - FirmwareDownload::Initialize
    - FirmwareDownload::Deinitialize
    - FirmwareDownload::Information
    - FirmwareDownload::Deactivated
    - string (empty-string return of `Information()` and `Initialize` success)
- plugin/FirmwareDownload.h:
    - FirmwareDownload
    - FirmwareDownload::Notification
    - FirmwareDownload::Notification::Notification
    - FirmwareDownload::Notification::~Notification
    - FirmwareDownload::Notification::Activated
    - FirmwareDownload::Notification::Deactivated
    - FirmwareDownload::Notification::OnFirmwareAvailable
    - FirmwareDownload::Deactivated
    - FirmwareDownload::~FirmwareDownload
- plugin/FirmwareDownloadImplementation.cpp:
    - FirmwareDownloadImplementation::FirmwareDownloadImplementation
    - FirmwareDownloadImplementation::~FirmwareDownloadImplementation
    - FirmwareDownloadImplementation::Register
    - FirmwareDownloadImplementation::Unregister
    - FirmwareDownloadImplementation::OnFirmwareAvailable
    - FirmwareDownloadImplementation::dispatchEvent
    - FirmwareDownloadImplementation::Dispatch
    - FirmwareDownloadImplementation::GetDownloadedFirmwareInfo
    - FirmwareDownloadImplementation::GetFirmwareDownloadPercent
    - FirmwareDownloadImplementation::SearchFirmware
    - FirmwareDownloadImplementation::GetDownloadState
    - FirmwareDownloadImplementation::GetDownloadFailureReason
- plugin/FirmwareDownloadImplementation.h:
    - FirmwareDownloadImplementation
    - FirmwareDownloadImplementation::Job
    - FirmwareDownloadImplementation::Job::Job
    - FirmwareDownloadImplementation::Job::~Job
    - FirmwareDownloadImplementation::Job::Create
    - FirmwareDownloadImplementation::Job::Dispatch
    - FirmwareDownloadImplementation::Register
    - FirmwareDownloadImplementation::Unregister
    - FirmwareDownloadImplementation::GetDownloadedFirmwareInfo
    - FirmwareDownloadImplementation::GetFirmwareDownloadPercent
    - FirmwareDownloadImplementation::SearchFirmware
    - FirmwareDownloadImplementation::GetDownloadState
    - FirmwareDownloadImplementation::GetDownloadFailureReason
    - FirmwareDownloadImplementation::dispatchEvent
    - FirmwareDownloadImplementation::Dispatch
    - FirmwareDownloadImplementation::OnFirmwareAvailable
    - _params (`Job` member holding the event parameters)
- plugin/Module.h:
    - MODULE_NAME (Plugin_FirmwareDownload)
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION
- plugin/CMakeLists.txt:
    - FirmwareDownload (shared library target)
    - FirmwareDownloadImplementation (shared library target)
- plugin/FirmwareDownload.conf.in:
    - Thunder plugin configuration
- plugin/FirmwareDownload.config:
    - CMake config generation

---

## Open Queries

1. **Stub methods (known gap).** `SearchFirmware`, `GetDownloadState`, `GetDownloadFailureReason`,
   `GetDownloadedFirmwareInfo` and `GetFirmwareDownloadPercent` return `ERROR_NONE` without setting
   output parameters, so JSON-RPC callers receive default-initialised data (empty strings, `0`/garbage for
   uninitialised `downloadPercent`/`isRebootDeferred`). Which firmware-download engine (for example
   `rdkfwupdater`) will back them, and over what transport?
2. **Nothing produces `OnFirmwareAvailable`.** `FirmwareDownloadImplementation::OnFirmwareAvailable`
   is public but has no caller. Who triggers it after `searchFirmware`?
3. **Value sets are undefined.** The allowed values of `downloadState` (for example `InProgress`,
   `Completed`, `Failed`, `Idle`?), `failureReason` (for example `NetworkError`) and `searchStatus`
   (only `0` is shown) are not enumerated in the API doc or interface.
4. **Error semantics.** Interface documents only `ERROR_NONE`. Should `SearchFirmware` return
   `ERROR_INPROGRESS` when a search or download is already running, and should query methods return
   `ERROR_UNAVAILABLE` when the engine is not reachable?
5. **Sink leak on destruction.** `~FirmwareDownloadImplementation` does not `Release` sinks that clients
   never unregistered. Should the list be drained in the destructor?
6. **Lock held during callbacks.** `Dispatch` calls sinks while holding `_adminLock`; a slow or re-entrant
   sink (calling `Register`/`Unregister`) can stall or re-enter. Should it iterate over a copy?
7. **Release-build null check.** `Register`/`Unregister` check `notification` only with `ASSERT`; a null
   pointer in a release build is dereferenced (`AddRef`). Should a null check return `ERROR_BAD_REQUEST`?
8. **Unused state.** `_service` in the implementation is never set (no `IConfiguration`), and `_instance`
   is never read.
9. **Metadata vs config mismatch.** `Metadata<>` declares no preconditions while `FirmwareDownload.conf.in`
   sets `Platform`. Which is authoritative?
10. **Doc inconsistencies.** `FirmwareDownload.md` lists `locator` as `libWPEFrameworkFirmwareDownload.so`
    but `conf.in` sets the implementation library; the doc's `searchFirmware` lists "Events Triggered: None"
    although it triggers `onFirmwareAvailable`; the doc example shows `rebootImmediately: true` while the
    interface example uses `false`.
11. **Information() is empty.** Should it return build/version metadata?
12. **Performance baselines** (dispatch latency, memory) are unmeasured.
13. **L1 tests do not exist.** The 90% line-coverage goal in Conformance Testing cannot be verified until
    the L1 suite is added.

## References

- `entservices-apis/docs/apis/FirmwareDownload.md` (generated API reference)
- `entservices-apis/apis/FirmwareDownload/IFirmwareDownload.h` (interface, `@json 1.0.0`)
- `ARCHITECTURE.md`, `PRODUCT.md`, `README.md` in this repository
- `.github/instructions/*.instructions.md` (plugin, lifecycle, module, config and cmake rules)
- Thunder: https://rdkcentral.github.io/Thunder/

## Change History

- 2026-12-22 - Copilot (explore session) - Initial FirmwareDownload plugin spec generated from code and API reference.
- 2026-12-22 - openspec-templater - Verified against spec template; section order and mandatory sections (Covered Code, Open Queries, Change History) confirmed, no content changed.
