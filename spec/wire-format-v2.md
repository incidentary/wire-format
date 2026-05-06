# Incidentary Wire Format — v2

**Status:** Current  
**Schema version:** `"2"`  
**Supersedes:** `spec/wire-format-v1.md`

This is the canonical specification for the Incidentary universal ingest protocol. All v2-compatible agents (SDKs, operators, adapters) and the ingest server must conform to this document.

---

## 0. Design contract

Wire Format v2 encodes one commitment: **the wire format is a pure transport contract**. It describes what an event is and who sent it. It makes no guarantees about where the event goes, how it is stored, or what storage tier it lands in. Those decisions belong to the server's routing policy, which is an internal implementation detail invisible to senders.

This contract has one specific consequence: no field in this spec encodes a ClickHouse table name, a storage backend, a retention tier, or a pipeline name. Senders describe events. The server decides what to do with them.

---

## 1. What is new in v2

| Change | v1 | v2 |
|---|---|---|
| `event_class` field | Client-sent, mapped to ClickHouse table | **Removed.** Server derives routing from `kind` |
| `capture_mode` semantics | Storage directive ("store as SKELETON") | **Data fidelity declaration** ("I sent SKELETON-fidelity data") |
| Source identity | Flat `service_id` + `environment` at batch level | Structured `resource` block (OTel-aligned) + `agent` block |
| `sdk_version` per-event | Repeated on every event | Removed. Lives in `agent.version` once per batch |
| `wall_ts_ns` | Per-event occurrence timestamp (int64 ns) | Renamed `occurred_at`. Semantics unchanged |
| `trace_id` | Required on every event unconditionally | Required for application-domain kinds; absent for all others |
| `span_id` | Absent | Added per-event (W3C Trace Context / OTel interop) |
| Two timestamps | `wall_ts_ns` only | `occurred_at` (sender) + `observed_at` (server-stamped at receipt) |
| Kind taxonomy | 5 kinds (HTTP_IN, HTTP_OUT, QUEUE_PUBLISH, QUEUE_CONSUME, INTERNAL) | 30+ kinds across application, infrastructure, deployment, and incident domains |
| DB queries | Forced into `INTERNAL` kind | First-class `DB_QUERY` kind |
| RPC / gRPC | Forced into `HTTP_IN` / `HTTP_OUT` | First-class `RPC_SERVER` / `RPC_CLIENT` kinds |
| Webhook classification | `event_type: "webhook_in"` on `HTTP_IN` kind | Unchanged: webhook is an event_type, not a kind. Kind describes topology direction |
| Infrastructure events | Not representable | `K8S_*` and `CLOUD_*` kinds |
| Deployment events | Not representable | `DEPLOY_*` kinds |
| Incident lifecycle events | Not representable | `INCIDENT_*` kinds |
| Custom / extension events | Not representable | `CUSTOM` kind + `type` field |
| Deduplication (K8s series) | Not representable | `series` block per event |
| Response diagnostic data | `accepted` + `dropped` counts only | Adds `drop_reasons` map (closed vocabulary) |
| Versioning header | `X-Incidentary-SDK-Version` | `X-Incidentary-Agent-Version` |

---

## 2. Compatibility with v1

**v1 endpoint** (`POST /api/v1/ingest/batch`) remains operational for a minimum of **12 months** after v2 reaches General Availability. No changes are made to the v1 endpoint, v1 response format, or v1 validation rules.

**v2 endpoint** is `POST /api/v2/ingest`. The v1 and v2 endpoints share the same authentication mechanism (Bearer token) and the same workspace model, but their payloads, validation rules, and response formats are independent.

**Internal translation:** The server normalizes all accepted payloads to a common internal representation. v1 batches are translated at the ingest boundary; the storage layer knows only the normalized form.

**v1 → v2 field mapping** is documented in section 18.

---

## 3. Transport

### 3.1 Endpoint

```
POST /api/v2/ingest
Content-Type: application/json
Authorization: Bearer <api_key>
X-Incidentary-Agent-Version: <semver>
```

The primary wire format is JSON over HTTPS. The Protocol Buffers schema in `proto/incidentary/v2/ingest.proto` is the formal machine-readable definition; JSON remains the required encoding for all v2 agents.

### 3.2 Request headers

| Header | Required | Purpose |
|---|---|---|
| `Authorization` | Yes | `Bearer <api_key>`. Service token or agent token issued per workspace. |
| `Content-Type` | Yes | Must be `application/json`. |
| `X-Incidentary-Agent-Version` | Yes | Semver of the agent sending this batch. Used for version gating (see section 14). |
| `X-Incidentary-Incident-Id` | No | When present, wires this flush into the incident's ingest log. |

### 3.3 Propagation headers

These headers are forwarded on every outbound HTTP call between instrumented services. They carry trace context across service boundaries.

| Header | Type | Required | Purpose |
|---|---|---|---|
| `x-incidentary-trace-id` | UUID string | Yes | Groups all events in a distributed trace. Every service in a single request chain shares this value. See section 7.1 (Event IDs) for UUID version guidance. |
| `x-incidentary-parent-ce` | UUID string | No | Names the specific event in the calling service that triggered this call. Required for causal linkage. If absent, the receiving service's events appear as a separate root in the graph. |
| `traceparent` | W3C Trace Context | No | Accepted and correlated when present. Enables interop with OpenTelemetry collectors and W3C-compatible tracers. |
| `tracestate` | W3C Trace Context | No | Accepted and stored alongside `traceparent` when present. |

SDKs inject `x-incidentary-trace-id` and `x-incidentary-parent-ce` automatically when using instrumented HTTP clients. If `traceparent` is also present, the server extracts the W3C trace ID for correlation, but `x-incidentary-trace-id` remains the authoritative identity field for causal chain assembly.

---

## 4. Batch envelope

The top-level payload sent to `POST /api/v2/ingest`.

```json
{
  "specversion": "2",

  "resource": { ... },
  "agent": { ... },

  "capture_mode": "SKELETON",
  "flushed_at": 1733103000000000000,
  "schema_url": null,

  "events": [ ... ]
}
```

### 4.1 Batch envelope fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `specversion` | string | Yes | Always `"2"`. Server returns HTTP 422 on any other value. |
| `resource` | object | Yes | Source context constant for the entire batch. See section 5. |
| `agent` | object | Yes | Agent identity. See section 6. |
| `capture_mode` | string | Yes | `"SKELETON"` or `"FULL"`. **Data fidelity declaration.** See section 9. |
| `flushed_at` | int64 | Yes | Unix nanosecond timestamp when this batch was assembled. Must be `> 0`. |
| `schema_url` | string or null | No | Reserved. Link to a schema registry entry when the registry is available. Ignored by the server in v2. |
| `events` | array | Yes | Array of event objects. Must be non-empty. Maximum 10,000 events per batch. |

---

## 5. Resource block

The `resource` block describes the entity that is **emitting** this batch. It is constant for all events in the batch. For SDK agents, this is the instrumented service. For K8s operator agents, this is the operator instance, not the services being observed.

Fields use OpenTelemetry semantic convention dot-notation keys.

```json
"resource": {
  "service.name":            "payment-service",
  "service.version":         "v1.2.3",
  "service.namespace":       "checkout",
  "service.git_sha":         "a84d88e7554fc1fa21bcebb4664bedfce69fe9aa",
  "deployment.environment":  "production",

  "host.name":               "ip-10-0-1-5.ec2.internal",

  "k8s.cluster.name":        "prod-cluster-ams3",
  "k8s.namespace.name":      "production",
  "k8s.pod.name":            "payment-service-7d9f6b-xkp2m",
  "k8s.pod.uid":             "550e8400-e29b-41d4-a716-446655440000",
  "k8s.deployment.name":     "payment-service",
  "k8s.node.name":           "worker-3",

  "cloud.provider":          "aws",
  "cloud.region":            "us-east-1",
  "cloud.account.id":        "123456789012",
  "cloud.platform":          "aws_ec2",
  "cloud.availability_zone": "us-east-1b"
}
```

### 5.1 Resource field requirements by agent type

| Field | `sdk` | `k8s_operator` | `cloud_webhook` | `cicd_webhook` | `incident_webhook` |
|---|---|---|---|---|---|
| `service.name` | Required | Optional (operator name) | Optional | Optional | Optional |
| `service.version` | Recommended | — | — | — | — |
| `deployment.environment` | Recommended | — | — | — | — |
| `service.git_sha` | Recommended | — | — | — | — |
| `k8s.cluster.name` | Optional | **Required** | — | — | — |
| `k8s.namespace.name` | Optional | Recommended | — | — | — |
| `k8s.pod.name` | Optional | Recommended | — | — | — |
| `cloud.provider` | Optional | Optional | Optional | — | — |
| `cloud.region` | Optional | Optional | Optional | — | — |

All other resource fields are optional for all agent types.

### 5.2 Service identity for multi-service batches

`resource.service.name` is the emitting agent's service identity. Per-event `service_id` identifies the service **the event is about**, which differs for K8s operator agents reporting on multiple services.

**Precedence rule:** Per-event `service_id` is always authoritative for service registration and trace assembly. When `service_id` is absent from an event, the server falls back to `resource.service.name`. For `k8s_operator` agents sending infrastructure-domain events, per-event `service_id` is required (drop reason: `SCHEMA_VIOLATION` if absent).

---

## 6. Agent block

The `agent` block identifies who is sending this batch.

```json
"agent": {
  "type":         "sdk",
  "version":      "1.4.0",
  "language":     "go",
  "workspace_id": "org_abc123",
  "telemetry":    { ... }
}
```

### 6.1 Agent fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `type` | string | Yes | Agent type enum. See section 6.2. |
| `version` | string | Yes | Semver of the agent. Used for version gating. |
| `language` | string | No | For SDK agents: `"nodejs"`, `"go"`, `"python"`, `"dotnet"`, `"java"`, `"ruby"`. |
| `workspace_id` | string | Yes | Must match the authenticated token's workspace. Server returns HTTP 422 on mismatch. |
| `telemetry` | object | No | Agent self-diagnostics. See section 6.3. |

### 6.2 Agent types

| Value | Description |
|---|---|
| `sdk` | Incidentary SDK deployed in an instrumented service |
| `k8s_operator` | Incidentary Kubernetes operator watching a cluster |
| `cloud_webhook` | Adapter receiving cloud provider webhooks (AWS EventBridge, GCP Eventarc, Azure Event Grid) |
| `cicd_webhook` | Adapter receiving CI/CD webhooks (GitHub Actions, ArgoCD, GitLab CI, CircleCI, Flux) |
| `incident_webhook` | Adapter receiving incident management webhooks (PagerDuty, Opsgenie) |
| `otlp_bridge` | OpenTelemetry Collector exporter bridging OTLP spans to v2 |

The server validates that the event kinds in the batch are consistent with the declared agent type. A `sdk` agent sending `K8S_POD_CRASH` events is rejected with `AGENT_TYPE_MISMATCH`. See section 15 for the full validation table.

### 6.3 Agent telemetry

Optional SDK self-diagnostics. When present, all fields are optional.

| Field | Type | Purpose |
|---|---|---|
| `queue_depth` | int64 | Events in the flush queue at batch assembly time |
| `dropped_ce_count` | int64 | Events dropped by the SDK since the last successful flush |
| `flush_latency_ms` | int64 | Time to assemble and serialize this batch (ms) |
| `ring_buffer_size` | int64 | Current ring buffer capacity in number of events |

---

## 7. Event fields — universal envelope

Every event in the `events` array, regardless of kind domain, carries this envelope.

```json
{
  "id":          "550e8400-e29b-41d4-a716-446655440000",
  "kind":        "HTTP_SERVER",
  "type":        null,
  "severity":    "error",
  "occurred_at": 1733103000000000001,
  "service_id":  "payment-service",

  "trace_id":    "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
  "parent_id":   "550e8400-e29b-41d4-a716-446655440000",
  "span_id":     "1a2b3c4d5e6f7a8b",

  "event_type":  "http_server",
  "status_code": 500,
  "duration_ns": 340000000,

  "series":      null,
  "attributes":  { ... },
  "detail":      { ... },

  "captured_before_alert": false,
  "ring_buffer_seq":       1042
}
```

### 7.1 Universal event fields

**Event IDs.** Every `id`, `trace_id`, and `parent_id` MUST be a valid
UUID per [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562). SDKs SHOULD
generate **UUIDv4**; servers accept UUIDv1, v4, and v7 transparently
since the binary representation is identical across versions. Servers
MUST NOT reject events based on UUID version.

UUIDv4 is the recommended version for every identifier an SDK mints —
`id`, `trace_id`, `parent_id`, batch identifiers, and any externally
visible token (invite codes, share-URL slugs, CSRF nonces, OAuth
state, password-reset tokens). v4 has two concrete properties that
justify the unified recommendation:

1. **No recoverable timestamp.** v4 is 122 bits of CSPRNG random, with
   no embedded creation time. UUIDv7's 48-bit millisecond prefix is a
   side channel that leaks the creation moment to any recipient —
   unacceptable for values that may cross a trust boundary.
2. **No loss of storage locality.** The Incidentary server schema
   already carries time locality in an explicit `i64` nanosecond
   column (`wall_ts_ns` / `occurred_at`) that sits *before* the UUID
   in every ClickHouse sort key. ClickHouse additionally compares
   UUIDs second-half-first for historical reasons, so UUIDv7's
   timestamp prefix contributes nothing to sparse-index ordering or
   pruning in any case.

Earlier drafts of this spec (pre-2026-04-22) recommended UUIDv7 on
the grounds that time-ordered IDs would improve ClickHouse ingest
locality. That reasoning was wrong for our schema: ClickHouse stores
the sort key on the second half of the UUID and uses an explicit
`i64` timestamp column for ordering, so a time-prefixed UUID
contributes nothing to ingest locality.

Custom ingest clients MAY continue to send UUIDv1 or UUIDv7 — the
server does not reject on version — but UUIDv4 is the
forward-looking recommendation and is what all first-party
Incidentary SDKs generate as of release ≥ 2.1.

This guidance does **not** bump the wire format version. The wire
format version remains `2`; mixed-version traffic interoperates
cleanly.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | UUID string | Yes | Unique identifier for this event. Used for deduplication on retry. Replaces v1 `ce_id`. |
| `kind` | string | Yes | Operation kind. See section 8. |
| `type` | string or null | Conditional | CloudEvents-compatible type string. Required when `kind` is `CUSTOM`, absent or null otherwise. See section 8.2. |
| `severity` | string | Yes | Severity level. See section 7.2. |
| `occurred_at` | int64 | Yes | When the event occurred, in Unix nanoseconds. Must be `> 0`. Replaces v1 `wall_ts_ns`. For `series` events, this is the first occurrence (see section 11). |
| `service_id` | string | Yes (conditional) | The service this event is about. Required for `k8s_operator` agents on infrastructure-domain kinds. For `sdk` agents, defaults to `resource.service.name` when absent. See section 5.2. |
| `trace_id` | UUID string | Conditional | Required for application-domain kinds. Absent for all other kind domains. See section 7.3. |
| `parent_id` | UUID string or null | Conditional | The event that caused this one. Present only for application-domain kinds. Null or absent = trace root. Replaces v1 `parent_ce_id`. |
| `span_id` | 8-byte hex string | Conditional | W3C Trace Context / OTel span ID. Present for application-domain kinds when W3C interop is needed. Optional. |
| `event_type` | string | No | Refined semantic label within a kind. See section 10. Derived from `kind` when absent. |
| `status_code` | int32 | Conditional | Required for application-domain kinds. See section 12 for non-HTTP conventions. |
| `duration_ns` | int64 | Conditional | Required for application-domain kinds. How long the operation took, in nanoseconds. |
| `series` | object or null | No | Deduplication metadata for repeated events. See section 11. |
| `attributes` | object or null | No | Per-kind structured metadata. See section 13. |
| `detail` | object or null | No | Rich operational context. Present only when `capture_mode` is `FULL`. See section 9.1. |
| `captured_before_alert` | bool | No | SDK diagnostic: whether this event was in the ring buffer before an alert was raised. |
| `ring_buffer_seq` | int64 | No | SDK diagnostic: ordering sequence from the SDK ring buffer. |

> **`occurred_at` range:** The server rejects events with `occurred_at` ≤ 0 (drop reason: `INVALID_TIMESTAMP`). The server does not enforce a maximum staleness window in v2, but events more than 7 days in the past may be subject to out-of-range partition writes. SDKs should flush frequently.

> **`parent_id` encoding:** A missing `parent_id` field is equivalent to `"parent_id": null`. Both indicate a trace root. SDKs may encode either form; the server treats them identically.

### 7.2 Severity levels

| Value | Meaning | HTTP equivalent |
|---|---|---|
| `trace` | Finest-grained diagnostic information | — |
| `debug` | Diagnostic information for development | — |
| `info` | Normal operation, informational | 2xx |
| `warning` | Degraded but operational | 4xx |
| `error` | Operation failed | 5xx |
| `fatal` | Unrecoverable failure | — |

For HTTP operations, severity is derived from `status_code` when absent. For non-HTTP operations, SDKs should set severity explicitly. `status_code >= 500` implies `error`; `status_code >= 400` implies `warning`; `status_code < 400` implies `info`.

### 7.3 Trace context requirements

`trace_id` presence is determined by the event's kind domain:

| Kind domain | `trace_id` | `parent_id` | `span_id` |
|---|---|---|---|
| Application (HTTP_SERVER, HTTP_CLIENT, DB_QUERY, QUEUE_*, RPC_*, JOB, INTERNAL) | **Required** | Optional | Optional |
| Infrastructure (K8S_*, CLOUD_*) | Not used. Absent or ignored. | Not used. | Not used. |
| Deployment (DEPLOY_*) | Not used. | Not used. | Not used. |
| Incident (INCIDENT_*) | Not used. | Not used. | Not used. |
| Custom (CUSTOM) | Not used. | Not used. | Not used. |

An application-domain event missing `trace_id` is dropped with reason `SCHEMA_VIOLATION`. This validation occurs after routing (the server first determines the kind domain, then validates required fields for that domain).

---

## 8. Kind taxonomy

`kind` is the stable causal contract at the instrumentation boundary. It identifies the structural category of what happened. The kind taxonomy is organized into five domains. The domain is not a wire format field — it is the server's internal classification of each kind value.

### 8.1 Application domain

Application-domain events participate in the causal graph. They require `trace_id`, `status_code`, and `duration_ns`.

| Kind | Direction | Replaces v1 | Meaning |
|---|---|---|---|
| `HTTP_SERVER` | Inbound | `HTTP_IN` | Inbound HTTP/HTTPS request received by this service |
| `HTTP_CLIENT` | Outbound | `HTTP_OUT` | Outbound HTTP/HTTPS request sent by this service |
| `DB_QUERY` | Internal | `INTERNAL` (forced) | Database query (SQL, NoSQL, key-value) |
| `DB_CONNECT` | Internal | `INTERNAL` (forced) | Database connection acquisition (explicit pooling, reconnect) |
| `QUEUE_PUBLISH` | Outbound | `QUEUE_PUBLISH` | Message published to a queue, topic, or stream |
| `QUEUE_CONSUME` | Inbound | `QUEUE_CONSUME` | Message consumed from a queue, topic, or stream |
| `RPC_SERVER` | Inbound | `HTTP_IN` (forced) | Inbound gRPC, Thrift, or custom RPC call |
| `RPC_CLIENT` | Outbound | `HTTP_OUT` (forced) | Outbound gRPC, Thrift, or custom RPC call |
| `JOB` | Internal | `INTERNAL` (event_type alias) | Background job or scheduled task execution (complete lifecycle) |
| `INTERNAL` | Internal | `INTERNAL` | Internal operation with no external dependency |

> **Note on webhooks:** Inbound and outbound webhooks use `HTTP_SERVER` and `HTTP_CLIENT` respectively. Webhook semantics are expressed via `event_type: "webhook_in"` or `event_type: "webhook_out"` in `attributes`. `kind` describes call topology direction; `event_type` provides the semantic label. The SDK cannot reliably identify a webhook at instrumentation time — the `event_type` annotation is an optional application-level hint.

### 8.2 Infrastructure domain

Infrastructure-domain events do not participate in the causal graph. They carry no `trace_id`. They are associated with causal graphs by time-window and `service_id` correlation at trace assembly time.

**Kubernetes:**

| Kind | Meaning |
|---|---|
| `K8S_POD_CRASH` | Container crash / exponential back-off / failed start |
| `K8S_OOM_KILL` | Container killed by the Linux OOM killer (exit code 137) |
| `K8S_EVICTION` | Pod evicted due to node resource pressure (memory, disk, PIDs) |
| `K8S_NODE_PRESSURE` | Node-level memory, disk, or PID pressure detected |
| `K8S_DEPLOY_ROLLOUT` | Deployment rolling update event |
| `K8S_HPA_SCALE` | HorizontalPodAutoscaler scale event (scale-up or scale-down) |
| `K8S_SCHEDULE_FAIL` | Pod could not be scheduled (`FailedScheduling` reason) |
| `K8S_IMAGE_PULL_FAIL` | Container image pull failed |
| `K8S_POD_STARTED` | Container started successfully |
| `K8S_POD_TERMINATED` | Container terminated (graceful shutdown) |

**Cloud providers:**

| Kind | Meaning |
|---|---|
| `CLOUD_INSTANCE_CHANGE` | VM / compute instance state change (start, stop, terminate) |
| `CLOUD_TASK_CHANGE` | Container task / serverless function state change (ECS, Cloud Run, Lambda) |
| `CLOUD_DB_EVENT` | Managed database event (failover, restart, maintenance) |
| `CLOUD_FUNCTION_ERROR` | Serverless function invocation failure / retry exhaustion |
| `CLOUD_STORAGE_EVENT` | Object storage event (upload, delete) relevant to an incident |

### 8.3 Deployment domain

Deployment-domain events describe software delivery. They do not participate in the causal graph but are correlated with incident timelines by `service_id`, `deployment.environment`, and `occurred_at`.

| Kind | Meaning |
|---|---|
| `DEPLOY_STARTED` | Deployment pipeline started |
| `DEPLOY_SUCCEEDED` | Deployment completed successfully |
| `DEPLOY_FAILED` | Deployment failed |
| `DEPLOY_CANCELLED` | Deployment was cancelled |
| `DEPLOY_ROLLED_BACK` | Deployment was rolled back to a previous version |

### 8.4 Incident domain

Incident-domain events describe the lifecycle of an incident in an external incident management system.

| Kind | Meaning |
|---|---|
| `INCIDENT_TRIGGERED` | Incident created / alert fired |
| `INCIDENT_ACKNOWLEDGED` | Incident acknowledged by a responder |
| `INCIDENT_RESOLVED` | Incident resolved |
| `INCIDENT_ESCALATED` | Incident escalated to a different team or severity |
| `INCIDENT_ANNOTATED` | Note or annotation added to the incident |

### 8.5 Custom / extension

| Kind | `type` field | Meaning |
|---|---|---|
| `CUSTOM` | Required | Third-party or custom event type not covered by the standard taxonomy |

When `kind` is `CUSTOM`, the `type` field must be a non-empty string following reverse-DNS notation: `com.mycompany.feature_flag.toggled`. The server applies workspace routing policy to `CUSTOM` events. By default, `CUSTOM` events are rejected with `UNKNOWN_KIND` unless the workspace has enabled custom event routing.

The `type` field must be absent or null for all non-`CUSTOM` kinds. Sending `type` alongside a standard kind is a `SCHEMA_VIOLATION`.

---

## 9. Capture mode

`capture_mode` is a **data fidelity declaration**. It describes the richness of the payload the SDK captured at instrumentation time. It is not a storage directive — the server determines retention and storage fidelity independently through the pre-arm state machine.

| Mode | When | What the SDK captured |
|---|---|---|
| `SKELETON` | Normal steady-state operation | Timing, status codes, and causal structure only. `detail` is absent. `attributes` contains only the minimal causal metadata (route templates, operation names, error types). Request and response bodies are not captured. |
| `FULL` | Pre-arm or active incident mode | Complete operational context. `detail` is present. `attributes` contains full HTTP semantics, DB query text, queue message IDs. Request/response size estimates and allowlisted headers are included. |

**The distinction between SKELETON and FULL is determined by what the SDK captured, not by what the server stores.** If an incident triggers and the pre-arm state machine promotes storage to full fidelity, but the SDK has only buffered SKELETON data, the server cannot reconstruct what it did not receive. `capture_mode` tells the server what to expect in the payload so it can correctly assess completeness.

The server uses `capture_mode` to:

1. Validate `detail` presence — if `capture_mode` is `FULL` and `detail` is absent on an application-domain event, the server logs a completeness warning but does not reject the event.
2. Record per-flush fidelity in the ingest log for incident completeness scoring.
3. Determine whether to request FULL mode from the SDK in the next flush (via `X-Capture-Mode-Requested` response header — see section 16.2).

---

### 9.1 Detail metadata (`detail`)

When `capture_mode` is `FULL`, SDKs may attach a `detail` object to application-domain events. This field is omitted in `SKELETON` mode. The structure is unchanged from v1.

| Field | Type | Purpose |
|---|---|---|
| `method` | string | HTTP method (`GET`, `POST`, etc.) |
| `route_key` | string | Resolved route key for downstream edge matching |
| `route_template` | string | URL route template (e.g., `/orders/:id/checkout`) |
| `request_bytes` | int64 | Request body size in bytes |
| `response_bytes` | int64 | Response body size in bytes |
| `request_headers` | map\<string, string\> | Allowlisted request headers (filtered by SDK config) |
| `response_headers` | map\<string, string\> | Allowlisted response headers (filtered by SDK config) |
| `retry` | object | Retry detection metadata (see below) |
| `downstream` | object | Downstream service identity (see below) |
| `local_error_classification` | string | `"none"`, `"timeout"`, or `"cancelled"` |
| `payload_snippet` | string | Truncated and redacted payload excerpt (if enabled in SDK config) |

**`retry` object:**

| Field | Type | Purpose |
|---|---|---|
| `explicit_observed` | bool or null | Whether an explicit retry was detected |
| `key_quality` | string | Retry key quality: `"explicit"`, `"route_template"`, `"logical_edge"`, `"normalized_url"`, `"unknown"` |
| `edge_key` | string | Hashed key for retry grouping |
| `operation_key` | string | Operation identifier for retry correlation |

**`downstream` object:**

| Field | Type | Purpose |
|---|---|---|
| `edge_key` | string | Raw target hostname (e.g., `payments.internal`) |
| `service` | string | Resolved service name (if known) |
| `operation_name` | string | Operation name on the downstream service |
| `key_quality` | string | Same values as `retry.key_quality` |

> **Privacy:** When `detail` capture is enabled, internal DNS hostnames and allowlisted headers are transmitted to the Incidentary backend. Configure header allowlists appropriately for your data classification requirements.

---

## 10. Event type vocabulary

`event_type` provides a semantic label within an operation kind. It is optional. When absent, the server derives the canonical default from `kind`. `event_type` must be compatible with its parent kind — a mismatch results in a `SCHEMA_VIOLATION` drop.

`event_type` values use `lowercase_snake_case`.

| `event_type` | Parent kind(s) | Meaning |
|---|---|---|
| `http_server` | `HTTP_SERVER` | Standard inbound HTTP request (default for HTTP_SERVER) |
| `http_client` | `HTTP_CLIENT` | Standard outbound HTTP request (default for HTTP_CLIENT) |
| `webhook_in` | `HTTP_SERVER` | Inbound webhook from an external system |
| `webhook_out` | `HTTP_CLIENT` | Outbound webhook to an external system |
| `grpc_server` | `RPC_SERVER` | Inbound gRPC call |
| `grpc_client` | `RPC_CLIENT` | Outbound gRPC call |
| `thrift_server` | `RPC_SERVER` | Inbound Apache Thrift call |
| `thrift_client` | `RPC_CLIENT` | Outbound Apache Thrift call |
| `queue_publish` | `QUEUE_PUBLISH` | Standard queue message publish (default for QUEUE_PUBLISH) |
| `queue_consume` | `QUEUE_CONSUME` | Standard queue message consume (default for QUEUE_CONSUME) |
| `stream_publish` | `QUEUE_PUBLISH` | Message published to a streaming topic (Kafka, Kinesis) |
| `stream_consume` | `QUEUE_CONSUME` | Message consumed from a streaming topic |
| `db_query` | `DB_QUERY` | Database query execution (default for DB_QUERY) |
| `db_transaction` | `DB_QUERY` | Database transaction (BEGIN/COMMIT/ROLLBACK) |
| `db_connect` | `DB_CONNECT` | Database connection acquisition (default for DB_CONNECT) |
| `job_start` | `JOB` | Background job started (use with `job_end` for lifecycle tracking) |
| `job_end` | `JOB` | Background job completed (default for JOB) |
| `internal_task` | `INTERNAL` | Internal operation (default for INTERNAL) |
| `cache_get` | `INTERNAL` | Cache read (hit or miss) |
| `cache_set` | `INTERNAL` | Cache write |

The vocabulary is **additive**: new event types may be added in future spec revisions. An SDK sending an unrecognized `event_type` receives a `SCHEMA_VIOLATION` drop for that event.

---

## 11. Series (deduplication)

Some event sources, notably Kubernetes and cloud providers, deduplicate repeated occurrences of the same event. Rather than emitting one event object per occurrence, they emit a single object with an occurrence count and a time range. The `series` block encodes this.

```json
"series": {
  "count":    47,
  "first_at": 1733100600000000000,
  "last_at":  1733101920654321000
}
```

**`occurred_at` for series events is set to `series.first_at`** — the time the problem started. This is the value the timeline assembly layer uses for ordering and causal anchoring. `series.last_at` is display metadata indicating when the event was last observed.

For events that occur once, `series` is `null`.

| Field | Type | Required | Notes |
|---|---|---|---|
| `count` | uint32 | Yes | Total number of occurrences. Minimum 2 (if `series` is present). |
| `first_at` | int64 | Yes | Unix nanoseconds of the first occurrence. Must equal `occurred_at` on the event. |
| `last_at` | int64 | Yes | Unix nanoseconds of the most recent occurrence. Must be `>= first_at`. |

> **Validation:** If `series` is present and `count < 2`, the event is dropped with `SCHEMA_VIOLATION`. If `first_at != occurred_at`, the event is dropped with `SCHEMA_VIOLATION`. If `last_at < first_at`, the event is dropped with `SCHEMA_VIOLATION`.

---

## 12. Status code conventions

`status_code` is required for application-domain events. For non-HTTP operations, use these conventions:

| Kind | Success | Error | Unknown / N/A |
|---|---|---|---|
| `HTTP_SERVER` | Actual HTTP response status | Actual HTTP response status | — |
| `HTTP_CLIENT` | Actual HTTP response status | Actual HTTP response status | `0` (no response received) |
| `DB_QUERY`, `DB_CONNECT` | `200` | `500` | `0` |
| `QUEUE_PUBLISH`, `QUEUE_CONSUME` | `200` | `500` | `0` |
| `RPC_SERVER`, `RPC_CLIENT` | `200` (gRPC OK) | gRPC status code × 100, or `500` | `0` |
| `JOB` | `200` | `500` | `0` |
| `INTERNAL` | `200` | `500` | `0` |

`0` indicates the operation completed but has no meaningful status code (e.g., a fire-and-forget queue publish where delivery confirmation is unavailable).

For `RPC_SERVER` / `RPC_CLIENT` with gRPC, the recommended encoding is: multiply the gRPC status code by 100 (e.g., gRPC UNAVAILABLE = 14 → `status_code: 1400`). This preserves gRPC semantics in the existing integer field without introducing a new field.

---

## 13. Attributes schemas

`attributes` is a per-kind structured metadata object. Keys follow OpenTelemetry semantic convention dot-notation. Values are strings, numbers, or booleans only — nested objects and arrays are not permitted.

### 13.1 Constraints

| Constraint | Limit |
|---|---|
| Maximum keys | 64 (increased from v1's 32 to accommodate richer K8s and deployment attributes) |
| Value types | String, number, boolean only |
| String value length | Truncated to 2,048 characters |
| Nested objects | Dropped (top-level keys only) |
| Arrays | Dropped |

### 13.2 Application domain attributes

**HTTP_SERVER / HTTP_CLIENT:**

| Key | Type | Recommended for |
|---|---|---|
| `http.request.method` | string | Both |
| `http.route` | string | HTTP_SERVER |
| `http.response.status_code` | number | Both |
| `url.path` | string | HTTP_SERVER |
| `url.full` | string | HTTP_CLIENT |
| `server.address` | string | HTTP_CLIENT |
| `server.port` | number | HTTP_CLIENT |
| `error.type` | string | Both, when status >= 400 |
| `user_agent.original` | string | HTTP_SERVER |
| `network.protocol.version` | string | Both (`"1.1"`, `"2"`, `"3"`) |

**DB_QUERY:**

| Key | Type | Notes |
|---|---|---|
| `db.system.name` | string | `postgresql`, `mysql`, `redis`, `mongodb`, `elasticsearch`, etc. |
| `db.namespace` | string | Database name |
| `db.operation.name` | string | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `FIND`, etc. |
| `db.collection.name` | string | Table or collection name |
| `db.query.text` | string | Parameterized query (no literal values) |
| `server.address` | string | DB host |
| `error.type` | string | When query failed |

**QUEUE_PUBLISH / QUEUE_CONSUME:**

| Key | Type | Notes |
|---|---|---|
| `messaging.system` | string | `kafka`, `aws.sqs`, `rabbitmq`, `google.pubsub`, etc. |
| `messaging.destination.name` | string | Queue or topic name |
| `messaging.operation.type` | string | `publish` or `process` |
| `messaging.message.id` | string | System-assigned message ID |
| `messaging.consumer.group.name` | string | Consumer group (QUEUE_CONSUME) |
| `error.type` | string | When operation failed |

**RPC_SERVER / RPC_CLIENT:**

| Key | Type | Notes |
|---|---|---|
| `rpc.system` | string | `grpc`, `thrift`, `connect` |
| `rpc.service` | string | Protobuf service name |
| `rpc.method` | string | Method name |
| `rpc.grpc.status_code` | number | gRPC status code (0 = OK) |
| `error.type` | string | When call failed |
| `server.address` | string | RPC target host |

### 13.3 Infrastructure domain attributes

**K8S_POD_CRASH / K8S_OOM_KILL / K8S_EVICTION:**

| Key | Type | Notes |
|---|---|---|
| `k8s.pod.name` | string | Full pod name |
| `k8s.namespace.name` | string | Kubernetes namespace |
| `k8s.node.name` | string | Node the pod was running on |
| `k8s.container.name` | string | Container name within the pod |
| `k8s.reason` | string | K8s event reason (`OOMKilled`, `BackOff`, `Evicted`) |
| `k8s.message` | string | Human-readable event message (max 1 KiB) |
| `k8s.exit_code` | number | Container exit code (137 for OOMKill) |
| `k8s.restart_count` | number | Container restart count at event time |
| `k8s.resource.kind` | string | `Pod`, `Deployment`, `Node`, etc. |
| `k8s.reporting_controller` | string | K8s component that generated the event |

**K8S_DEPLOY_ROLLOUT:**

| Key | Type | Notes |
|---|---|---|
| `k8s.deployment.name` | string | Deployment name |
| `k8s.namespace.name` | string | Kubernetes namespace |
| `k8s.rollout.status` | string | `progressing`, `complete`, `failed` |
| `k8s.rollout.revision` | number | Deployment revision number |

**K8S_HPA_SCALE:**

| Key | Type | Notes |
|---|---|---|
| `k8s.hpa.name` | string | HPA name |
| `k8s.namespace.name` | string | Kubernetes namespace |
| `k8s.hpa.current_replicas` | number | Replicas before scaling |
| `k8s.hpa.desired_replicas` | number | Replicas after scaling |
| `k8s.hpa.min_replicas` | number | HPA minimum |
| `k8s.hpa.max_replicas` | number | HPA maximum |
| `k8s.reason` | string | `ScaleUp`, `ScaleDown`, `DesiredReplicas` |

### 13.4 Deployment domain attributes

| Key | Type | Notes |
|---|---|---|
| `deploy.environment` | string | Target environment (`production`, `staging`) |
| `deploy.commit_sha` | string | Git commit SHA being deployed |
| `deploy.branch` | string | Source branch |
| `deploy.version` | string | Semver or image tag |
| `deploy.author.email` | string | Deployer email |
| `deploy.author.name` | string | Deployer name |
| `deploy.source` | string | `github-actions`, `argocd`, `gitlab-ci`, `circleci`, `flux`, `tekton` |
| `deploy.repository` | string | Repository URL |
| `deploy.pipeline_url` | string | Link to the CI/CD run |
| `deploy.duration_seconds` | number | Total pipeline duration |
| `deploy.failure_reason` | string | Human-readable failure reason, when `kind` is `DEPLOY_FAILED` |

### 13.5 Incident domain attributes

| Key | Type | Notes |
|---|---|---|
| `incident.id` | string | External system incident ID |
| `incident.title` | string | Incident title / alert name |
| `incident.urgency` | string | `high` or `low` |
| `incident.priority` | string | `P1`, `P2`, `P3`, etc. |
| `incident.source` | string | `pagerduty`, `opsgenie`, `victorops` |
| `incident.url` | string | Link to the incident in the external system |
| `incident.assignee` | string | Currently assigned responder |
| `incident.escalation_policy` | string | Active escalation policy name |

---

## 14. Version negotiation

Agents below the minimum supported version receive HTTP 426 Upgrade Required:

```json
{
  "error": {
    "code": "AGENT_VERSION_TOO_OLD",
    "message": "Agent version 1.2.0 is below minimum 1.4.0. Upgrade at https://docs.incidentary.io/sdk/upgrade.",
    "minimum_version": "1.4.0",
    "current_version": "1.2.0"
  }
}
```

Version gating is enforced per `agent.type`. The minimum version for each agent type is configured server-side and can be updated without a wire format change.

---

## 15. Validation rules

Validation occurs in the following order. All violations result in individual event drops with the appropriate `drop_reason`, not batch-level rejection (unless the batch envelope itself is invalid).

**Batch-level validation (returns HTTP 4xx, entire batch rejected):**

| Rule | Response |
|---|---|
| `specversion` ≠ `"2"` | HTTP 422, `error: "UNSUPPORTED_VERSION"` |
| `agent.workspace_id` mismatch with authenticated token | HTTP 422, `error: "WORKSPACE_MISMATCH"` |
| `Authorization` header absent or invalid | HTTP 401 |
| Agent version below minimum | HTTP 426 |
| Rate limit exceeded | HTTP 429 |
| Monthly quota exhausted | HTTP 429 |
| `events` array empty | HTTP 422 |
| `events` array exceeds 10,000 | HTTP 422 |

**Per-event validation (event dropped, rest of batch continues):**

| Rule | Drop reason |
|---|---|
| `occurred_at` ≤ 0 or not a valid int64 | `INVALID_TIMESTAMP` |
| `kind` not in accepted vocabulary | `UNKNOWN_KIND` |
| `kind` is `CUSTOM` and `type` is absent or null | `UNKNOWN_KIND` |
| `type` is set alongside a non-`CUSTOM` kind | `SCHEMA_VIOLATION` |
| `series` present and `count < 2` | `SCHEMA_VIOLATION` |
| `series` present and `first_at != occurred_at` | `SCHEMA_VIOLATION` |
| `series` present and `last_at < first_at` | `SCHEMA_VIOLATION` |
| Application-domain kind and `trace_id` absent | `SCHEMA_VIOLATION` |
| Application-domain kind and `status_code` absent | `SCHEMA_VIOLATION` |
| Application-domain kind and `duration_ns` absent | `SCHEMA_VIOLATION` |
| `event_type` not in accepted vocabulary | `SCHEMA_VIOLATION` |
| `event_type` incompatible with `kind` | `SCHEMA_VIOLATION` |
| `k8s_operator` agent, infrastructure-domain kind, `service_id` absent | `SCHEMA_VIOLATION` |
| `sdk` agent sending infrastructure, deployment, or incident-domain kinds | `AGENT_TYPE_MISMATCH` |
| `k8s_operator` agent sending application-domain kinds | `AGENT_TYPE_MISMATCH` |
| `id` already accepted within dedup window (workspace-scoped, best-effort) | `DUPLICATE_EVENT` |

**Agent type / kind domain compatibility matrix:**

| Agent type | Application | Infrastructure | Deployment | Incident | Custom |
|---|---|---|---|---|---|
| `sdk` | ✓ | ✗ | ✗ | ✗ | ✓ |
| `k8s_operator` | ✗ | ✓ | ✓ | ✗ | ✓ |
| `cloud_webhook` | ✗ | ✓ | ✗ | ✗ | ✓ |
| `cicd_webhook` | ✗ | ✗ | ✓ | ✗ | ✓ |
| `incident_webhook` | ✗ | ✗ | ✗ | ✓ | ✓ |
| `otlp_bridge` | ✓ | ✓ | ✗ | ✗ | ✓ |

---

## 16. Ingest response

### 16.1 Success response (HTTP 200)

```json
{
  "accepted": 847,
  "dropped":  3,
  "drop_reasons": {
    "INVALID_TIMESTAMP": 1,
    "SCHEMA_VIOLATION":  2
  }
}
```

| Field | Type | Purpose |
|---|---|---|
| `accepted` | uint32 | Number of events successfully ingested |
| `dropped` | uint32 | Number of events rejected |
| `drop_reasons` | map\<string, uint32\> | Per-reason drop counts. Keys are drawn from the closed vocabulary below. Present only when `dropped > 0`. |

**`drop_reasons` vocabulary (closed enum):**

| Code | Meaning | SDK action |
|---|---|---|
| `INVALID_TIMESTAMP` | `occurred_at` is invalid or out of range | Fix SDK clock or timestamp generation |
| `SCHEMA_VIOLATION` | Required field missing, wrong type, or constraint violated | Fix SDK event construction |
| `UNKNOWN_KIND` | `kind` not in accepted vocabulary | Upgrade SDK or fix kind value |
| `DUPLICATE_EVENT` | Event `id` already accepted within dedup window | Reduce duplicate flush retries |
| `AGENT_TYPE_MISMATCH` | Event kind not valid for the sending agent type | Fix agent configuration |
| `RATE_LIMITED` | Workspace rate limit exceeded | Reduce flush frequency |
| `CAPACITY_LIMIT` | Monthly event quota exhausted | Upgrade plan or reduce event volume |
| `WORKSPACE_SUSPENDED` | Workspace not authorized to ingest | Contact support |

> **SDK contract:** SDKs must not branch on `drop_reasons` key values for correctness-critical behavior. `drop_reasons` is diagnostic information for developers. The only behavioral contract is: if `dropped > 0`, log a warning with the `drop_reasons` map for developer visibility.

> **Unknown reason codes:** SDKs may encounter reason codes not in the above vocabulary if the server has been updated and the SDK has not. Treat unknown reason codes as `SCHEMA_VIOLATION` for logging purposes.

### 16.2 Advisory response headers

| Header | Values | Purpose |
|---|---|---|
| `X-Usage-Warning` | `"warning"` or `"critical"` | Workspace approaching monthly CE quota |
| `X-Usage-CE-Ratio` | Decimal string (e.g., `"0.85"`) | Current usage as fraction of plan limit |
| `X-Capture-Mode-Requested` | `"FULL"` | Pre-arm state machine requesting full-fidelity capture for the next flush |

SDKs must log `X-Usage-Warning` but must not stop sending events based on it. SDKs should honor `X-Capture-Mode-Requested` by switching to FULL capture on the next flush cycle.

### 16.3 Error responses

| Status | Meaning | Retryable |
|---|---|---|
| 401 | Invalid or missing API key | No |
| 403 | Forbidden (service count exceeds plan limit) | No |
| 422 | Batch-level validation failure (wrong `specversion`, workspace mismatch, malformed payload) | No |
| 426 | Agent version below minimum | No — upgrade first |
| 429 | Rate limited or monthly quota exhausted | Yes (rate limit); No (quota) |
| 503 | Server temporarily unavailable | Yes — exponential backoff |

SDKs must retry on 429 (rate limit) and 5xx errors using exponential backoff with jitter. The maximum retry window should be bounded per the SDK's flush interval configuration.

---

## 17. Limits

| Constraint | v1 | v2 | Enforcement |
|---|---|---|---|
| Services per workspace | Plan-dependent | Plan-dependent | HTTP 403 on batch |
| Causal events per month | Plan-dependent | Plan-dependent | HTTP 429 on batch |
| Events per batch | No hard limit | 10,000 | HTTP 422 on batch |
| `service_id` length | 256 chars | 256 chars | Event dropped |
| `deployment.environment` length | 128 chars (batch field) | 128 chars (resource field) | Event dropped |
| `attributes` keys | 32 | 64 | Excess keys dropped |
| `attributes` string value length | 1,024 chars | 2,048 chars | Truncated |
| `detail.payload_snippet` length | Unbounded | 4,096 chars | Truncated |
| `type` field length | — | 256 chars | Event dropped with `SCHEMA_VIOLATION` |

---

## 18. Causal truth rule

The causal truth rule is unchanged from v1.

The only causal edge authority is explicit parent propagation:

- `parent_id` present: causal edge is **explicit** and authoritative.
- `parent_id` absent: event is a trace root for that segment.

Event vocabulary never infers causal edges. The SDK at the call site is the only component that knows whether service A called service B. Server-side inference from timing or topology is not used — it has a false positive rate that scales with traffic volume, and clock skew between services corrupts timing-based heuristics.

---

## 19. Field mapping: v1 → v2

Complete field mapping for SDK migration.

**Batch envelope:**

| v1 field | v2 location | Change |
|---|---|---|
| `schema_version` | `specversion` | Renamed. Value `"2"`. |
| `workspace_id` | `agent.workspace_id` | Moved to `agent` block |
| `service_id` | `resource.service.name` | Moved to `resource` block |
| `environment` | `resource.deployment.environment` | Moved to `resource` block |
| `flushed_at` | `flushed_at` | Unchanged. int64 nanoseconds. |
| `capture_mode` | `capture_mode` | Semantics reframed. See section 9. |
| `deploy_id` | `resource.service.version` | Moved to `resource` block |
| `git_sha` | `resource.service.git_sha` | Moved to `resource` block |
| `sdk_telemetry.sdk_version` | `agent.version` | Moved to `agent` block |
| `sdk_telemetry.sdk_language` | `agent.language` | Moved to `agent` block |
| `sdk_telemetry.queue_depth` | `agent.telemetry.queue_depth` | Moved to `agent.telemetry` |
| `sdk_telemetry.dropped_ce_count` | `agent.telemetry.dropped_ce_count` | Moved to `agent.telemetry` |
| `sdk_telemetry.flush_latency_ms` | `agent.telemetry.flush_latency_ms` | Moved to `agent.telemetry` |

**Per-event fields:**

| v1 field | v2 field | Change |
|---|---|---|
| `ce_id` | `id` | Renamed |
| `trace_id` | `trace_id` | Unchanged. Conditionally required (application-domain only). |
| `parent_ce_id` | `parent_id` | Renamed |
| `service_id` | `service_id` | Unchanged |
| `wall_ts_ns` | `occurred_at` | Renamed. Semantics: first occurrence for series events. |
| `kind` | `kind` | Expanded taxonomy. `HTTP_IN` → `HTTP_SERVER`, `HTTP_OUT` → `HTTP_CLIENT`. |
| `event_type` | `event_type` | Expanded vocabulary. `http_in` → `http_server`, `http_out` → `http_client`. |
| `event_class` | **Removed** | Server-derived. Not a client field in v2. |
| `status` | `status_code` | Renamed |
| `duration_ns` | `duration_ns` | Unchanged |
| `sdk_version` | **Removed** | Moved to `agent.version` at batch level |
| `event_attrs` | `attributes` | Renamed. Key schema expanded. |
| `detail` | `detail` | Unchanged structure |
| `captured_before_alert` | `captured_before_alert` | Unchanged |
| `ring_buffer_seq` | `ring_buffer_seq` | Unchanged |

**New fields in v2 (no v1 equivalent):**

| Field | Location | Purpose |
|---|---|---|
| `resource` | Batch | OTel-aligned source context (K8s, cloud, host) |
| `agent.type` | Batch | Agent type discriminator |
| `schema_url` | Batch | Reserved for schema registry |
| `type` | Event | CloudEvents-compatible extension type (CUSTOM kind only) |
| `severity` | Event | Severity level |
| `span_id` | Event | W3C / OTel span ID |
| `series` | Event | Deduplication metadata for K8s / cloud repeated events |
| `drop_reasons` | Response | Per-reason drop diagnostic counts |

---

## 20. Complete examples

### 20.1 SDK batch — SKELETON mode (normal operation)

```json
{
  "specversion": "2",
  "resource": {
    "service.name":           "checkout-api",
    "service.version":        "v2.4.1",
    "service.git_sha":        "a84d88e7554fc1fa21bcebb4664bedfce69fe9aa",
    "deployment.environment": "production",
    "host.name":              "ip-10-0-1-5.ec2.internal",
    "k8s.cluster.name":       "prod-us-east-1",
    "k8s.namespace.name":     "production",
    "k8s.pod.name":           "checkout-api-7d9f6b-xkp2m",
    "cloud.provider":         "aws",
    "cloud.region":           "us-east-1"
  },
  "agent": {
    "type":         "sdk",
    "version":      "1.4.0",
    "language":     "go",
    "workspace_id": "org_01ABCDEF",
    "telemetry": {
      "queue_depth":      0,
      "dropped_ce_count": 0,
      "flush_latency_ms": 2
    }
  },
  "capture_mode": "SKELETON",
  "flushed_at":   1733103000000000000,
  "schema_url":   null,
  "events": [
    {
      "id":          "550e8400-e29b-41d4-a716-446655440000",
      "kind":        "HTTP_SERVER",
      "type":        null,
      "severity":    "error",
      "occurred_at": 1733103000000000001,
      "service_id":  "checkout-api",
      "trace_id":    "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "parent_id":   null,
      "span_id":     "1a2b3c4d5e6f7a8b",
      "event_type":  "http_server",
      "status_code": 500,
      "duration_ns": 45000000,
      "series":      null,
      "attributes": {
        "http.request.method":       "POST",
        "http.route":                "/orders/:id/checkout",
        "http.response.status_code": 500,
        "error.type":                "InternalServerError"
      },
      "detail": null,
      "captured_before_alert": false,
      "ring_buffer_seq": 1042
    },
    {
      "id":          "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "kind":        "DB_QUERY",
      "type":        null,
      "severity":    "error",
      "occurred_at": 1733103000005000000,
      "service_id":  "checkout-api",
      "trace_id":    "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "parent_id":   "550e8400-e29b-41d4-a716-446655440000",
      "span_id":     "2b3c4d5e6f7a8b9c",
      "event_type":  "db_query",
      "status_code": 500,
      "duration_ns": 35000000,
      "series":      null,
      "attributes": {
        "db.system.name":     "postgresql",
        "db.namespace":       "orders",
        "db.operation.name":  "SELECT",
        "db.collection.name": "order_items",
        "error.type":         "connection_timeout",
        "server.address":     "pg-primary.internal"
      },
      "detail": null,
      "captured_before_alert": false,
      "ring_buffer_seq": 1043
    }
  ]
}
```

### 20.2 K8s operator batch — infrastructure events with series

```json
{
  "specversion": "2",
  "resource": {
    "k8s.cluster.name":    "prod-us-east-1",
    "k8s.namespace.name":  "production",
    "cloud.provider":      "aws",
    "cloud.region":        "us-east-1"
  },
  "agent": {
    "type":         "k8s_operator",
    "version":      "0.3.0",
    "workspace_id": "org_01ABCDEF"
  },
  "capture_mode": "SKELETON",
  "flushed_at":   1733103060000000000,
  "schema_url":   null,
  "events": [
    {
      "id":          "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "kind":        "K8S_OOM_KILL",
      "type":        null,
      "severity":    "error",
      "occurred_at": 1733100600000000000,
      "service_id":  "payment-service",
      "series": {
        "count":    5,
        "first_at": 1733100600000000000,
        "last_at":  1733102100000000000
      },
      "attributes": {
        "k8s.pod.name":              "payment-service-7d9f6b-xkp2m",
        "k8s.namespace.name":        "production",
        "k8s.node.name":             "worker-3",
        "k8s.container.name":        "payment-service",
        "k8s.reason":                "OOMKilled",
        "k8s.message":               "Container payment-service exceeded memory limit of 512Mi",
        "k8s.exit_code":             137,
        "k8s.restart_count":         5,
        "k8s.resource.kind":         "Pod",
        "k8s.reporting_controller":  "kubelet"
      }
    },
    {
      "id":          "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "kind":        "K8S_HPA_SCALE",
      "type":        null,
      "severity":    "warning",
      "occurred_at": 1733100900000000000,
      "service_id":  "payment-service",
      "series":      null,
      "attributes": {
        "k8s.hpa.name":               "payment-service-hpa",
        "k8s.namespace.name":         "production",
        "k8s.hpa.current_replicas":   3,
        "k8s.hpa.desired_replicas":   8,
        "k8s.hpa.min_replicas":       2,
        "k8s.hpa.max_replicas":       10,
        "k8s.reason":                 "ScaleUp"
      }
    }
  ]
}
```

### 20.3 CI/CD webhook batch — deployment event

```json
{
  "specversion": "2",
  "resource": {
    "service.name": "payment-service"
  },
  "agent": {
    "type":         "cicd_webhook",
    "version":      "1.0.0",
    "workspace_id": "org_01ABCDEF"
  },
  "capture_mode": "SKELETON",
  "flushed_at":   1733103090000000000,
  "schema_url":   null,
  "events": [
    {
      "id":          "c3d4e5f6-a7b8-9012-cdef-123456789012",
      "kind":        "DEPLOY_SUCCEEDED",
      "type":        null,
      "severity":    "info",
      "occurred_at": 1733103000000000000,
      "service_id":  "payment-service",
      "series":      null,
      "attributes": {
        "deploy.environment":      "production",
        "deploy.commit_sha":       "a84d88e7554fc1fa21bcebb4664bedfce69fe9aa",
        "deploy.branch":           "main",
        "deploy.version":          "v2.4.1",
        "deploy.author.email":     "jane@example.com",
        "deploy.author.name":      "Jane Smith",
        "deploy.source":           "github-actions",
        "deploy.repository":       "github.com/myorg/payment-service",
        "deploy.pipeline_url":     "https://github.com/myorg/payment-service/actions/runs/987654321",
        "deploy.duration_seconds": 119
      }
    }
  ]
}
```

---

## 21. Versioning contract

**v2 is the current stable version.** v1 remains supported per the compatibility commitment in section 2.

For v2 itself:

- **No field removals** from the `events` array universal envelope or the batch envelope.
- **No semantic changes** to existing fields.
- **No new required fields** in the `events` universal envelope.
- **New optional `attributes` keys** may be added to any domain schema without a spec revision.
- **New `kind` values** may be added as additive extensions. SDKs must handle unknown `kind` values gracefully (the server accepts them; SDKs receiving them in responses must not error).
- **New `event_type` values** may be added. SDKs sending an unrecognized `event_type` receive `SCHEMA_VIOLATION` — this is the intended behavior during the deprecation window of old vocabulary.
- **New `drop_reasons`** may be added. SDKs must treat unknown reason codes as `SCHEMA_VIOLATION` for logging purposes.

Breaking changes require a v3 endpoint. The minimum parallel support window between v2 and v3 is 12 months.
