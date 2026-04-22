# Changelog

All notable changes to the Incidentary wire format specification are
recorded here. This log tracks *spec* changes — the on-wire format
version (`wireFormatVersion`) bumps only on breaking protocol changes.

The format is loosely inspired by
[Keep a Changelog](https://keepachangelog.com/).

## Unreleased (wire format v2)

### Clarified

- **Event ID generation.** SDKs SHOULD generate **UUIDv7** (RFC 9562)
  for `Event.id`, `trace_id`, `parent_id`, and `span_id`. Servers
  continue to accept UUIDv1, v4, and v7 transparently — the binary
  representation is identical across versions and servers MUST NOT
  reject events based on UUID version.

  Generating v7 produces time-ordered IDs, materially improving
  ClickHouse sort-key locality on hot ingest paths.

  **No wire-format version bump.** Both v4-producing and v7-producing
  clients interoperate with any server running wire format v2. The
  `wireFormatVersion` field that SDKs send in every batch stays `2`.

  Spec: `spec/wire-format-v2.md` §7.1 (Event IDs).
  Proto: `proto/incidentary/v2/ingest.proto` — doc comments on
  `Event.id`, `trace_id`, `parent_id` and the propagation-header
  preamble.

- **Externally visible tokens carve-out.** The v7-recommendation above
  applies only to ingest event IDs (server-to-server). For externally
  visible tokens (invite codes, share-URL slugs, CSRF nonces, OAuth
  state, password-reset tokens), clients SHOULD generate **UUIDv4** to
  avoid leaking the token's creation time through the 48-bit millisecond
  prefix that v7 carries. Storage is unaffected — `uuid` columns accept
  either version. Added to `spec/wire-format-v2.md` §7.1.

## v2 — initial release

- Universal ingest protocol covering SDK, K8s operator, CI/CD webhook,
  and incident sources.
- `POST /api/v2/ingest` replaces `POST /api/v1/ingest/batch`.
- See `spec/wire-format-v2.md` for the full specification.
