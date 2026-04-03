# Incidentary Wire Format -- v1

**Status:** Frozen  
**Schema version:** `"1"`

This is the canonical specification for the Incidentary SDK-to-server ingest protocol. All SDKs and the ingest server must conform to this document.

---

## 1. Propagation headers

These headers must be forwarded on every outbound HTTP call between instrumented services. Without them, the receiving service's events will not be connected to the calling service in the causal graph.

| Header                    | Type           | Required | Purpose                                                                 |
| ------------------------- | -------------- | -------- | ----------------------------------------------------------------------- |
| `x-incidentary-trace-id`  | UUID v4 string | Yes      | Groups all events in a distributed trace. Every service in a single request chain shares this value. |
| `x-incidentary-parent-ce` | UUID v4 string | No       | Names the specific event in the calling service that triggered this call. Required for causal linkage. If absent, the receiving service's events appear as a separate root in the graph. |

SDKs inject these headers automatically when using instrumented HTTP clients. If using a custom HTTP client, inject them manually from the current request context.

---

## 2. Batch ingest payload

All events are sent as a JSON batch to:

```
POST /api/v1/ingest/batch
Content-Type: application/json
Authorization: Bearer <api_key>
X-Incidentary-SDK-Version: <semver>
```

The `X-Incidentary-SDK-Version` header is required from v1 onwards.

### 2.1 Batch envelope

| Field            | Type   | Required | Purpose                                                     |
| ---------------- | ------ | -------- | ----------------------------------------------------------- |
| `schema_version` | string | Yes      | Always `"1"` in the current format. Defaults to `"1"` if absent. |
| `workspace_id`   | string | Yes      | Workspace identifier.                                       |
| `service_id`     | string | Yes      | Service name for all events in this batch.                   |
| `environment`    | string | Yes      | Environment label (`production`, `staging`, etc.).           |
| `flushed_at`     | int64  | Yes      | Unix nanosecond timestamp when this batch was assembled.     |
| `capture_mode`   | string | Yes      | `"SKELETON"` or `"FULL"`. See section 5.                    |
| `events`         | array  | Yes      | Array of causal events. See section 3.                       |
| `deploy_id`      | string | No       | Deployment identifier (e.g., container image tag, release version). |
| `git_sha`        | string | No       | Git commit SHA of the currently deployed code.               |
| `sdk_telemetry`  | object | No       | SDK diagnostic metrics. See section 2.3.                     |

### 2.2 SDK telemetry

When present, `sdk_telemetry` provides observability into SDK health. All fields are optional.

| Field              | Type   | Purpose                                            |
| ------------------ | ------ | -------------------------------------------------- |
| `sdk_version`      | string | SDK version that produced this batch               |
| `sdk_language`     | string | SDK language identifier (`"nodejs"`, `"go"`, `"python"`) |
| `queue_depth`      | int64  | Events in flush queue at time of batch assembly    |
| `dropped_ce_count` | int64  | Events dropped since last successful flush         |
| `flush_latency_ms` | int64  | Time to assemble and serialize this batch (ms)     |

### 2.3 Example batch

```json
{
  "schema_version": "1",
  "workspace_id": "ws_01ABCDEF",
  "service_id": "checkout-api",
  "environment": "production",
  "flushed_at": 1733103000000000000,
  "capture_mode": "SKELETON",
  "events": [
    {
      "ce_id": "550e8400-e29b-41d4-a716-446655440000",
      "trace_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "parent_ce_id": null,
      "service_id": "checkout-api",
      "wall_ts_ns": 1733103000000000001,
      "kind": "HTTP_IN",
      "event_type": "http_in",
      "status": 200,
      "duration_ns": 45000000,
      "sdk_version": "0.2.0",
      "event_attrs": {
        "route_template": "/orders/:id/checkout"
      }
    },
    {
      "ce_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "trace_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "parent_ce_id": "550e8400-e29b-41d4-a716-446655440000",
      "service_id": "checkout-api",
      "wall_ts_ns": 1733103000010000000,
      "kind": "HTTP_OUT",
      "event_type": "http_out",
      "status": 503,
      "duration_ns": 35000000,
      "sdk_version": "0.2.0",
      "event_attrs": null
    }
  ]
}
```

---

## 3. Event fields

Each event in the `events` array has the following fields:

| Field          | Type           | Required | Purpose                                                                |
| -------------- | -------------- | -------- | ---------------------------------------------------------------------- |
| `ce_id`        | UUID v4 string | Yes      | Unique identifier for this event. Used to deduplicate on retry.        |
| `trace_id`     | UUID v4 string | Yes      | Which trace this event belongs to. All events in a distributed request chain share this value. |
| `parent_ce_id` | UUID v4 string or null | No | Which event caused this one. `null` for trace roots (the first event in a chain). |
| `service_id`   | string         | Yes      | Which service produced this event.                                     |
| `wall_ts_ns`   | int64          | Yes      | When the event occurred, in Unix nanoseconds.                          |
| `kind`         | string         | Yes      | Operation kind. See section 4.1.                                       |
| `event_type`   | string         | No       | Refined operation label. Derived from `kind` if absent. See section 4.2. |
| `event_class`  | string         | No       | Event classification (`"causal"` or `"context"`). Derived server-side. See section 4.3. |
| `status`       | int32          | Yes      | HTTP status code or equivalent. `200` for success, `5xx` for server errors. |
| `duration_ns`  | int64          | Yes      | How long the operation took, in nanoseconds.                           |
| `sdk_version`  | string         | Yes      | Semver string of the SDK that produced this event.                     |
| `event_attrs`  | object or null | No       | Optional metadata specific to the operation type. Persisted as opaque JSON. See section 3.1. |
| `detail`       | object or null | No       | Operation-specific metadata captured in `FULL` mode only. See section 5.1. |
| `captured_before_alert` | bool  | No       | Whether this event was in the ring buffer before an alert was raised. SDK diagnostic field. |
| `ring_buffer_seq` | int64      | No       | Ordering sequence from the SDK ring buffer. SDK diagnostic field. |

> **`parent_ce_id` encoding:** A missing `parent_ce_id` field is equivalent to `"parent_ce_id": null`. Both indicate a trace root. SDKs may encode either form; the server treats them identically.

> **`wall_ts_ns` range:** The server rejects events with `wall_ts_ns` ≤ 0 but does not enforce a time range beyond that. Clocks may drift between services; the server stores the SDK-provided value as-is and does not apply clock correction.

### 3.1 `event_attrs` constraints

SDKs should enforce these limits client-side. Values exceeding these constraints are silently dropped or truncated server-side.

| Constraint           | Limit                                     |
| -------------------- | ----------------------------------------- |
| Maximum keys         | 32                                        |
| Value types          | String, number, boolean only              |
| String value length  | Truncated to 1,024 characters             |
| Nested objects       | Dropped (top-level keys only)             |
| Arrays               | Dropped                                   |

---

## 4. Vocabulary

### 4.1 Operation kinds (`kind`)

`kind` is the stable causal contract -- the engine-level classification of what happened at an instrumentation boundary.

| Value            | Meaning                                        |
| ---------------- | ---------------------------------------------- |
| `HTTP_IN`        | Inbound HTTP request received by this service  |
| `HTTP_OUT`       | Outbound HTTP request sent by this service     |
| `QUEUE_PUBLISH`  | Message published to a queue or topic          |
| `QUEUE_CONSUME`  | Message consumed from a queue or topic         |
| `INTERNAL`       | Internal operation (jobs, tasks, DB queries)    |

### 4.2 Refined event types (`event_type`)

`event_type` provides a more specific label within an operation kind. If absent on ingest, the server derives the canonical default from `kind`.

| `event_type`    | Parent `kind`   | Meaning                                         |
| --------------- | --------------- | ----------------------------------------------- |
| `http_in`       | `HTTP_IN`       | Standard inbound HTTP request                   |
| `http_out`      | `HTTP_OUT`      | Standard outbound HTTP request                  |
| `queue_publish` | `QUEUE_PUBLISH` | Message published to a queue                    |
| `queue_consume` | `QUEUE_CONSUME` | Message consumed from a queue                   |
| `job_start`     | `INTERNAL`      | Background job started                          |
| `job_end`       | `INTERNAL`      | Background job completed                        |
| `webhook_in`    | `HTTP_IN`       | Inbound webhook from an external system         |
| `webhook_out`   | `HTTP_OUT`      | Outbound webhook to an external system          |
| `internal_task` | `INTERNAL`      | Internal operation (default for `INTERNAL` kind)|
| `db_query`      | `INTERNAL`      | Database query                                  |
| `grpc_in`       | `HTTP_IN`       | Inbound gRPC call (gRPC runs over HTTP/2)       |
| `grpc_out`      | `HTTP_OUT`      | Outbound gRPC call                              |

The vocabulary is **additive**: new event types may be added in future versions. An SDK sending an unrecognized `event_type` will receive a validation error. Event types must match their parent `kind` -- a mismatch is rejected.

### 4.3 Event class (`event_class`)

| Value      | Meaning                                                           |
| ---------- | ----------------------------------------------------------------- |
| `causal`   | This event participates in the causal graph.                      |
| `context`  | This event provides context but does not establish causal edges.  |

`event_class` from clients is accepted but not authoritative; the server derives the class from vocabulary rules.

---

## 5. Capture modes

| Mode       | When                                          | What is captured                                      |
| ---------- | --------------------------------------------- | ----------------------------------------------------- |
| `SKELETON` | Normal operation                              | Timing, status, and causal structure only              |
| `FULL`     | Elevated capture (pre-arm or active incident) | Skeleton plus optional detail metadata: headers, retry information, route templates, request/response size estimates |

The SDK manages capture mode automatically based on observed anomaly signals.

### 5.1 Detail metadata (`detail`)

When `capture_mode` is `FULL`, SDKs may attach a `detail` object to each event with richer operational context. This field is omitted in `SKELETON` mode.

| Field                        | Type               | Purpose                                                    |
| ---------------------------- | ------------------ | ---------------------------------------------------------- |
| `method`                     | string             | HTTP method (`GET`, `POST`, etc.)                          |
| `route_key`                  | string             | Resolved route key for downstream edge matching            |
| `route_template`             | string             | URL route template (e.g., `/orders/:id/checkout`)          |
| `request_bytes`              | int64              | Request body size in bytes                                 |
| `response_bytes`             | int64              | Response body size in bytes                                |
| `request_headers`            | map\<string,string\> | Allowlisted request headers (filtered by SDK config)     |
| `response_headers`           | map\<string,string\> | Allowlisted response headers (filtered by SDK config)    |
| `retry`                      | object             | Retry detection metadata. See below.                       |
| `downstream`                 | object             | Downstream service identity. See below.                    |
| `local_error_classification` | string             | `"none"`, `"timeout"`, or `"cancelled"`                    |
| `payload_snippet`            | string             | Truncated/redacted payload excerpt (if enabled in config)  |

**`retry` object:**

| Field               | Type         | Purpose                                      |
| -------------------- | ------------ | -------------------------------------------- |
| `explicit_observed` | bool or null | Whether an explicit retry was detected        |
| `key_quality`       | string       | Retry key quality: `"explicit"`, `"route_template"`, `"logical_edge"`, `"normalized_url"`, or `"unknown"` |
| `edge_key`          | string       | Hashed key for retry grouping                 |
| `operation_key`     | string       | Operation identifier for retry correlation    |

**`downstream` object:**

| Field            | Type   | Purpose                                                   |
| ---------------- | ------ | --------------------------------------------------------- |
| `edge_key`       | string | Raw target hostname (e.g., `payments.internal`)           |
| `service`        | string | Resolved service name (if known)                          |
| `operation_name` | string | Operation name on the downstream service                  |
| `key_quality`    | string | Quality of the edge key resolution (same values as retry) |

> **Privacy note:** When detail capture is enabled, internal DNS hostnames and allowlisted headers are transmitted to the Incidentary backend. Operators should configure header allowlists appropriately.

---

## 6. Causal truth rule

The only causal edge authority is explicit parent propagation:

- `parent_ce_id` present: causal edge is **explicit** and authoritative.
- `parent_ce_id` absent: event is contextual/standalone for that trace segment.

Event vocabulary never infers causal edges on its own. The SDK at the call site is the only component that knows whether service A called service B. Server-side inference from timing or topology is not used -- it has a false positive rate that scales with traffic volume, and clock skew between services corrupts timing-based heuristics.

---

## 7. Version negotiation

SDKs below the minimum supported version receive `HTTP 426 Upgrade Required`:

```json
{
  "error": {
    "code": "SDK_VERSION_TOO_OLD",
    "message": "SDK version X.Y.Z is below minimum A.B.C.",
    "minimum_version": "A.B.C",
    "current_version": "X.Y.Z"
  }
}
```

---

## 8. Versioning contract

The format is frozen at v1. This means:

- **No field removals**: if a field exists in v1, it will always be present in the schema.
- **No semantic changes**: the meaning of existing fields will not change.
- **No new required fields**: new optional fields may be added with safe defaults.

If a breaking change becomes unavoidable:

1. Introduce a v2 endpoint (`POST /api/v1/ingest/v2/batch` or new path). Do not modify v1.
2. Maintain both endpoints in parallel for the deprecation period (minimum 6 months).
3. Announce deprecation. Version-gate old SDKs via HTTP 426.
4. Track customer upgrade progress before sunsetting v1.

---

## 9. Status semantics

The `status` field uses HTTP status codes for HTTP operations. For non-HTTP operations, use these conventions:

| Operation kind    | Success | Failure | Unknown / N/A |
| ----------------- | ------- | ------- | -------------- |
| `HTTP_IN`         | Actual HTTP response status code             |
| `HTTP_OUT`        | Actual HTTP response status code             |
| `QUEUE_PUBLISH`   | `200`   | `500`   | `0`            |
| `QUEUE_CONSUME`   | `200`   | `500`   | `0`            |
| `INTERNAL`        | `200`   | `500`   | `0`            |

`0` indicates the operation completed but has no meaningful status code (e.g., a fire-and-forget queue publish where delivery confirmation is unavailable). SDKs should default to `200` for successful operations and `500` for failed ones when no native status code exists.

---

## 10. Deduplication

The `ce_id` field uniquely identifies each event:

- **Uniqueness:** SDKs must use UUID v4 to generate `ce_id` values, ensuring global uniqueness.
- **Retry semantics:** When retrying a failed batch, SDKs should resend the same events with the same `ce_id` values. This allows the server to detect and discard duplicates.
- **Scope:** Deduplication is best-effort, scoped to the workspace.
- **Guidance:** SDKs should not rely on server-side dedup as a primary correctness mechanism. Generate unique `ce_id` values and retry the full batch on transient failure.

---

## 11. Limits

The server enforces these constraints per workspace plan:

| Constraint                | Enforcement                             |
| ------------------------- | --------------------------------------- |
| Services per workspace    | Plan-dependent. Excess rejected (HTTP 403). |
| Causal events per month   | Plan-dependent quota. Excess rejected (HTTP 429). |
| `service_id` length       | 256 characters max. Events exceeding this are dropped. |
| `environment` length      | 128 characters max. Events exceeding this are dropped. |
| `event_attrs` size        | 32 keys max, values truncated per section 3.1. |

The server does not currently enforce a hard batch size or payload size limit. SDKs should use reasonable defaults (e.g., flush at 500-1,000 events or 1 MiB payload) to avoid excessive memory use and network timeouts.

---

## 12. Ingest response

### 12.1 Success response (HTTP 200)

```json
{
  "accepted": 42,
  "dropped": 3
}
```

| Field      | Type | Purpose                                             |
| ---------- | ---- | --------------------------------------------------- |
| `accepted` | int  | Number of events successfully ingested              |
| `dropped`  | int  | Number of events rejected due to validation errors  |

Events are dropped individually — a batch with some invalid events still ingests the valid ones.

### 12.2 Usage warning headers

When a workspace approaches its causal event quota, the server includes advisory headers:

| Header              | Values                      | Purpose                              |
| ------------------- | --------------------------- | ------------------------------------ |
| `X-Usage-Warning`   | `"warning"` or `"critical"` | Quota utilization severity           |
| `X-Usage-CE-Ratio`  | Decimal (e.g., `"0.85"`)    | Current usage as fraction of plan limit |

SDKs should log these warnings but must not stop sending events based on them.

### 12.3 Error responses

| Status | Meaning                         | When                                                              |
| ------ | ------------------------------- | ----------------------------------------------------------------- |
| 401    | Unauthorized                    | Invalid or missing API key                                        |
| 403    | Forbidden                       | Service count exceeds plan limit                                  |
| 422    | Unprocessable Entity            | Invalid `schema_version`, workspace ID mismatch, or malformed payload |
| 426    | Upgrade Required                | SDK version below minimum. See section 7.                         |
| 429    | Too Many Requests               | Monthly causal event quota exceeded or rate limited               |
