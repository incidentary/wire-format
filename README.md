# Incidentary Wire Format

Canonical specification and Protocol Buffers schema for the Incidentary universal ingest protocol.

## What this is

This package defines the contract between Incidentary agents (SDKs, operators, adapters) and the Incidentary ingest server. It is the single source of truth for:

- **Batch ingest payload** structure
- **Propagation headers** for distributed trace context
- **Operation kinds** and event type vocabulary across all event sources
- **Capture modes** (skeleton vs. full fidelity)
- **Version negotiation** semantics

## Contents

```
spec/
  wire-format-v1.md       v1 specification — frozen (SDK-only)
  wire-format-v2.md       v2 specification — current (universal: SDK, K8s, cloud, CI/CD, incident)
proto/
  incidentary/v1/
    ingest.proto           v1 Protocol Buffers schema
  incidentary/v2/
    ingest.proto           v2 Protocol Buffers schema
```

## Version status

| Version | Endpoint | Status |
|---------|----------|--------|
| v1 | `POST /api/v1/ingest/batch` | Frozen. Supported for ≥12 months after v2 GA. |
| v2 | `POST /api/v2/ingest` | Current. Universal format covering all event sources. |

v2 is a **pure transport contract** — it encodes no storage assumptions. Routing, table selection, and retention are internal server decisions invisible to senders.

## Using the protobuf

The `.proto` file defines the schema formally. To generate language bindings:

```bash
# Go — v2
protoc --go_out=gen/go --go_opt=paths=source_relative \
  proto/incidentary/v2/ingest.proto

# Python — v2
protoc --python_out=gen/python \
  proto/incidentary/v2/ingest.proto

# TypeScript (using ts-proto) — v2
protoc --plugin=protoc-gen-ts_proto=./node_modules/.bin/protoc-gen-ts_proto \
  --ts_proto_out=gen/ts \
  proto/incidentary/v2/ingest.proto
```

Generated code is excluded from version control (see `.gitignore`). Generate locally or in CI as needed.

**Note:** The primary wire format is JSON over HTTPS. The protobuf serves as a formal, machine-readable schema definition. Agents send JSON that conforms to this schema — protobuf binary encoding is not required.

## JSON wire format mapping

Protobuf enum names use standard prefixed conventions. On the JSON wire:

| Protobuf enum value            | JSON wire value      |
| ------------------------------ | -------------------- |
| `CE_KIND_HTTP_SERVER`          | `"HTTP_SERVER"`      |
| `CE_KIND_HTTP_CLIENT`          | `"HTTP_CLIENT"`      |
| `CE_KIND_K8S_POD_CRASH`        | `"K8S_POD_CRASH"`    |
| `CE_KIND_DEPLOY_FAILED`        | `"DEPLOY_FAILED"`    |
| `CE_KIND_INCIDENT_TRIGGERED`   | `"INCIDENT_TRIGGERED"` |
| `CAPTURE_MODE_SKELETON`        | `"SKELETON"`         |
| `AGENT_TYPE_SDK`               | `"sdk"`              |
| `AGENT_TYPE_K8S_OPERATOR`      | `"k8s_operator"`     |
| `EVENT_TYPE_HTTP_SERVER`       | `"http_server"`      |
| `EVENT_TYPE_WEBHOOK_IN`        | `"webhook_in"`       |
| `SEVERITY_ERROR`               | `"error"`            |

See `spec/wire-format-v2.md` section 19 for the complete v1 → v2 field mapping.

## For SDK implementers

If you are building an Incidentary SDK (v2):

1. Read `spec/wire-format-v2.md` for the full specification
2. Use `proto/incidentary/v2/ingest.proto` as a machine-readable reference
3. Send JSON payloads to `POST /api/v2/ingest` with `Content-Type: application/json`
4. Propagate `x-incidentary-trace-id` and `x-incidentary-parent-ce` on all outbound HTTP calls
5. Set `agent.type` to `"sdk"` and include `agent.workspace_id` matching your API key

For K8s operator, cloud webhook, CI/CD webhook, and incident webhook agents, see `spec/wire-format-v2.md` sections 5–6 for resource block requirements by agent type.

## License

Apache License 2.0 -- see [LICENSE](LICENSE).
