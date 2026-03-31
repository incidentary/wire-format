# Incidentary Wire Format

Canonical specification and Protocol Buffers schema for the Incidentary SDK-to-server ingest protocol.

## What this is

This package defines the contract between Incidentary SDKs (deployed in customer environments) and the Incidentary ingest server. It is the single source of truth for:

- **Batch ingest payload** structure (`POST /api/v1/ingest/batch`)
- **Propagation headers** for distributed trace context
- **Operation kinds** and event type vocabulary
- **Capture modes** (skeleton vs. full fidelity)
- **Version negotiation** semantics

## Contents

```
spec/
  wire-format-v1.md       Canonical v1 specification (human-readable)
proto/
  incidentary/v1/
    ingest.proto           Protocol Buffers schema definition
```

## Version status

The wire format is **frozen at v1**. This means:

- No field removals
- No semantic changes to existing fields
- No new required fields
- New optional fields with safe defaults are permitted (additive-only)

See `spec/wire-format-v1.md` for the full versioning contract and migration path.

## Using the protobuf

The `.proto` file defines the schema formally. To generate language bindings:

```bash
# Go
protoc --go_out=gen/go --go_opt=paths=source_relative \
  proto/incidentary/v1/ingest.proto

# Python
protoc --python_out=gen/python \
  proto/incidentary/v1/ingest.proto

# TypeScript (using ts-proto)
protoc --plugin=protoc-gen-ts_proto=./node_modules/.bin/protoc-gen-ts_proto \
  --ts_proto_out=gen/ts \
  proto/incidentary/v1/ingest.proto
```

Generated code is excluded from version control (see `.gitignore`). Generate locally or in CI as needed.

**Note:** The primary wire format is JSON over HTTP. The protobuf serves as a formal, machine-readable schema definition. SDKs are not required to use protobuf serialization -- they send JSON that conforms to this schema.

## JSON wire format mapping

The protobuf enum names use standard prefixed conventions (e.g., `CE_KIND_HTTP_IN`). On the JSON wire, these map to short uppercase strings:

| Protobuf enum value        | JSON wire value    |
| -------------------------- | ------------------ |
| `CE_KIND_HTTP_IN`          | `"HTTP_IN"`        |
| `CE_KIND_HTTP_OUT`         | `"HTTP_OUT"`       |
| `CAPTURE_MODE_SKELETON`    | `"SKELETON"`       |
| `EVENT_TYPE_HTTP_IN`       | `"http_in"`        |
| `EVENT_CLASS_CAUSAL`       | `"causal"`         |

See the spec for the complete mapping table.

## For SDK implementers

If you are building an Incidentary SDK:

1. Read `spec/wire-format-v1.md` for the full specification
2. Use `proto/incidentary/v1/ingest.proto` as a machine-readable reference
3. Send JSON payloads to `POST /api/v1/ingest/batch` -- protobuf binary encoding is not required
4. Propagate `x-incidentary-trace-id` and `x-incidentary-parent-ce` headers on all outbound HTTP calls

## License

Apache License 2.0 -- see [LICENSE](LICENSE).
