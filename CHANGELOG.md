# Changelog

## 1.4.26

- Update the Go module lock for `github.com/cenkalti/backoff/v7` v7.1.5.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.4.25

- Update the Go module lock for `cloud.google.com/go/cloudsqlconn` v1.27.4.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.4.24

- Update the Go module lock for `cloud.google.com/go/secretmanager` v1.26.0, `github.com/cenkalti/backoff/v7` v7.1.0.
- Rebuild the Linux AMD64 and ARM64 extension archives.

## 1.4.23

- Build from MCP Toolbox v1.21.0 and preserve the reviewed connector patches and approved profiles.
- Update the Go module lock for `github.com/gabriel-vasile/mimetype` v1.4.17, `github.com/grpc-ecosystem/grpc-gateway/v2` v2.35.0, `google.golang.org/genai` v1.85.0.

## 1.4.22

- Update the reviewed Go module lock for `cloud.google.com/go/alloydb` v1.34.0, `cloud.google.com/go/auth` v0.24.8, `cloud.google.com/go/cloudsqlconn` v1.27.3, `cloud.google.com/go/longrunning` v1.6.0, `cloud.google.com/go/monitoring` v1.33.0, `cloud.google.com/go/sql` v0.9.0, `cloud.google.com/go/trace` v1.19.0, `golang.org/x/crypto` v0.62.0, `google.golang.org/genai` v1.83.0.
- Rebuild the Linux AMD64 and ARM64 extension archives with the pinned Go toolchain.

## 1.4.21 - 2026-12-15

- Update the pinned Toolbox source to v1.20.0 and preserve the approved database profiles.
- Rebuild Linux AMD64 and ARM64 with the verified Go 1.27.5 SDK.
- Refresh the reviewed module lock for OTLP, gRPC, Google Cloud, and golang.org/x dependencies.
## 1.4.20 - 2026-12-05

- Update OpenTelemetry contrib instrumentation and autoprop to v0.73.0, and the linked propagators to v1.48.0.
- Update golang.org/x/crypto to v0.60.0 and rebuild Linux AMD64 and ARM64.

## 1.4.19 - 2026-12-04

- Update the pinned Toolbox source to v1.19.0 and preserve the approved database profiles.
- Update OpenTelemetry Go to v1.48.0, Google Gen AI to v1.80.0, GAX to v2.27.1 and Cloud SQL Connector to v1.27.2.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.

## 1.4.18 - 2026-12-02

- Update Google Enterprise Certificate Proxy to v0.3.26.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.

## 1.4.17 - 2026-12-01

- Update golang-jwt/jwt/v5 to v5.4.0.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.

## 1.4.16 - 2026-11-26

- Use the upstream Gorilla WebSocket masking fix for GHSA-w67g-5rqw-f597.
- Rebuild Linux AMD64 and ARM64 from the reviewed Go module lock.
- Update Google API to v0.317.0 and Google Cloud Auth to v0.24.5.

## 1.4.15 - 2026-11-24

- Update the pinned Toolbox source to v1.18.0 and refresh the reviewed Linux AMD64 and ARM64 dependency locks.
- Update Cloud SQL Connector, Spanner, LZ4 and the OpenTelemetry Auto SDK in the build graph.
- Retain the approved database profiles and the Flow Steward driver-binding contract.

## 1.4.14

- Refresh the locked Go dependency graph and rebuild the Linux AMD64 and ARM64 Toolbox payloads.

## 1.4.13

- Rebuild Linux AMD64 and ARM64 native payloads with grpc-gateway v2.34.0 and its required indirect modules on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Preserve the existing connector controls, approved profiles and dependency security fixes.

## 1.4.12

- Rebuild Linux AMD64 and ARM64 native payloads with github.com/jackc/puddle/v2 v2.2.4 on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Update the locked module checksums and native security floor so packaging rejects the superseded v2.2.3 dependency.

## 1.4.11

### Added

- Added a Support tab with links for reporting a problem, asking a question or requesting a feature in this extension's GitHub repository, and what to include in a report.

## 1.4.10

- Rebuild Linux AMD64 and ARM64 native payloads with google.golang.org/api v0.315.0 on the pinned Toolbox v1.17.0 and verified Go 1.27.4 baseline.
- Preserve the other selected dependency versions, connector controls and approved profiles; reject the superseded Google API module during package verification.


## 1.4.9

- Rebuild Toolbox 1.17.0 from pinned source for Linux AMD64 and ARM64.
- Update the reviewed Google, PostgreSQL and AWS module graph while retaining SQL/vector/profile controls.
- CI generates and verifies native provenance and package hashes before publication.


## 1.4.8

- Explain all 11 workflow actions with task-oriented names, connection requirements, field help and examples. Add an explicit SQL write form and a guide covering Dataset reads, parameterized SQL writes, document indexing and vector search. Existing action IDs, input contracts and runtime behavior are preserved.

## 1.4.7

- Move the stateless test launcher under `tests/` so installation correctly separates test-only import setup from extension runtime code. PostgreSQL queries, writes, pgvector operations and native payloads are unchanged.

## 1.4.4

- Rebuild with checksum-verified official Go 1.27.4 SDK security fixes. The pinned Go 1.27.3 image supplies only the bootstrap environment; Toolbox source, all 106 module pins and safety patches remain unchanged.

## 1.4.3

- Upgrade pinned Toolbox to v1.16.0, Go 1.27.3 and the reviewed dependency baseline. Port bound SQL and native safety checks to current driver interfaces while retaining approved connection profiles.

## 1.4.2

- Rebuild pinned Toolbox v1.3.0 with Go 1.26.10 and security dependency floors, preserving database safety patches and host behavior.

## 1.4.1

- Use the original official provider artwork in the catalog and extension icon. Runtime behavior is unchanged.

## 1.4.0

- Adds pgvector collections, document/chunk lifecycle and similarity search to existing direct PostgreSQL project connections.
- Preserves dataset reads, guarded SQL writes and managed connection profiles.
- Combines bound SQL and opt-in vector transport safety in one native executable per target archive.
- Uses the official PostgreSQL logo with brand attribution.

## 1.3.0

- Publish PostgreSQL as an independent extension and repository.
- Preserve installed IDs, native binaries and read/write behavior.
- Narrow settings, runtime profiles and user-facing pages to this database.
