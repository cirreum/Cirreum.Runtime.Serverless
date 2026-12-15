# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.0] - 2026-12-14

### Added

- The package adds a global using to the consuming application for `Cirreum.Runtime`. It takes
  effect when the application has `ImplicitUsings` enabled.

## [1.2.7] - 2026-12-14

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.2.6] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.2.5] - 2026-10-26

### Updated

- Re-pinned against the host-invocation wave: **`Cirreum.Domain`** 5.1.1, **`Cirreum.AuthenticationProvider`** 3.2.3, **`Cirreum.Services.Server`** 1.7.0, **`Cirreum.Services.Serverless`** 1.0.65, **`Cirreum.Services.Wasm`** 1.1.11 — where referenced.

## [1.2.4] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.2.3] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.2.2] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.2.1] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.2.0] - 2026-08-20

### Added

- **Interface-typed remote clients: `AddRemoteClient<TClient, TImplementation>`.** Registers a
  remote client resolved by service type — typically an interface — and implemented by a
  concrete typed client, matching the surface `Cirreum.Runtime.Wasm` gained in the same wave so
  the two hosts stay symmetric. Both forms (configure and pre-built options) are mirrored. The
  client name defaults to `TImplementation`, not `TClient`, so a client registered concretely
  and one registered behind an interface address the same named client.

### Changed

- The remote-client registration internals take the typed-client registration as a delegate, so
  the service-type-only and service-plus-implementation forms share one copy of the validation,
  de-duplication, and credential wiring rather than a second copy that could drift. No public
  behaviour changes.

### Updated

- Updated NuGet packages.

## [1.1.0] - 2026-08-04

### Added

- **Build-time deferred-log validation.** `Build` now fails when configuration-time checks
  wrote Warning-or-worse deferred entries — e.g. Domain's dead-operations check, whose
  operations will be denied on every dispatch. The `FlushDeferredLogs` startup task still
  surfaces informational entries once the host runs; config-time errors now stop the build
  instead of becoming a log line after startup. Mirrors the check the server builder has
  always run. ⚠️ Hosts that were starting with such errors present will now fail fast at
  build — that is the point.

## [1.0.54] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: `Cirreum.Domain` 4.0.1 / `Cirreum.AuthenticationProvider` 2.0.3 / `Cirreum.Services.*` repins).

## [1.0.53] - 2026-07-30

### Updated

- Updated NuGet packages — picks up the `Cirreum.Domain` 3.0.0 authorization-enforcement wave
  (fail-open operation-authorization fix + `IPolicyAuthorizer` rename) through the re-pinned
  spine/service packages; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.52] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.51] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.50] - 2026-07-22

### Updated

- Updated NuGet packages.

## [1.0.49] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.48] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.47] - 2026-07-08

### Updated

- Updated NuGet packages as part of the lower-layer changes.

## [1.0.46] - 2026-07-06

### Updated

- Updated NuGet packages.

## [1.0.45] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.44] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.43] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.41] - 2026-05-01

### Updated
- Updated NuGet packages.

