# Changelog

All notable changes to the Incidentary wire format specification are
recorded here. This log tracks *spec* changes — the on-wire format
version (`wireFormatVersion`) bumps only on breaking protocol changes.

The format is loosely inspired by
[Keep a Changelog](https://keepachangelog.com/).

## Unreleased (wire format v2)

### Changed

- **Event ID generation — unified on UUIDv4 (2026-04-22).** SDKs SHOULD
  now generate **UUIDv4** (RFC 9562) for every identifier they mint —
  `Event.id`, `trace_id`, `parent_id`, `span_id`, batch identifiers,
  and any externally visible token. This supersedes the earlier
  UUIDv7 recommendation.

  Two findings drove the reversal:

  1. **ClickHouse UUID ordering is second-half-first.** CH compares
     UUIDs as `(second_half_u64, first_half_u64)` for historical
     reasons, so v7's 48-bit timestamp prefix lands in the second
     comparison slot and contributes nothing to sparse-index ordering
     or pruning. The earlier claim that v7 "improves ClickHouse
     sort-key locality on hot ingest paths" was wrong.
  2. **Time locality is already carried by an `i64` column.** Every
     UUID-bearing table in the Incidentary server puts `wall_ts_ns` /
     `occurred_at` in the sort key *before* the UUID, so the UUID
     version is irrelevant to on-disk locality.

  v4 additionally has no recoverable timestamp, removing a side
  channel that was a real concern for any identifier that might cross
  a trust boundary. This collapses the earlier "v7 for internal IDs,
  v4 for bearers" split into one rule: UUIDv4 everywhere.

  Servers continue to accept UUIDv1, v4, and v7 transparently — the
  binary representation is identical across versions and servers MUST
  NOT reject events based on UUID version. Historical v7 data remains
  valid forever.

  **No wire-format version bump.** Mixed-version traffic interoperates
  cleanly; the `wireFormatVersion` field stays `2`.

  Spec: `spec/wire-format-v2.md` §7.1 (Event IDs).
  Proto: `proto/incidentary/v2/ingest.proto` — doc comments on
  `Event.id`, `trace_id`, `parent_id` and the propagation-header
  preamble remain accurate; only the recommended version changes.

## v2 — initial release

- Universal ingest protocol covering SDK, K8s operator, CI/CD webhook,
  and incident sources.
- `POST /api/v2/ingest` replaces `POST /api/v1/ingest/batch`.
- See `spec/wire-format-v2.md` for the full specification.
