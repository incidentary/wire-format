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

### 2.2 Example batch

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
| `event_attrs`  | object or null | No       | Optional metadata specific to the operation type. Persisted as opaque JSON. |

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
