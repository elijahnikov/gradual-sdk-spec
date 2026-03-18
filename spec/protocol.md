# Gradual SDK Protocol Specification

## Overview

The Gradual SDK protocol defines how client SDKs communicate with the Gradual edge service (Cloudflare Worker) to evaluate feature flags.

## Base URL

Default: `https://worker.gradual.so/api/v1`

## Authentication

All requests require an API key:
- **Init endpoint:** API key sent in the request body
- **All other endpoints:** `Authorization: Bearer <api_key>` header

## Endpoints

### 1. `POST /sdk/init`

Validates the API key and returns initialization status.

**Request:**
```json
{
  "apiKey": "gra_xxx"
}
```

**Response (200):**
```json
{
  "valid": true,
  "mauLimitReached": false
}
```

**Error Response:**
```json
{
  "valid": false,
  "error": "Invalid API key"
}
```

### 2. `GET /sdk/snapshot?environment=<slug>`

Fetches the current `EnvironmentSnapshot` containing all flags, segments, and metadata.

**Headers:**
- `Authorization: Bearer <api_key>`
- `If-None-Match: "<etag>"` (optional, for conditional fetch)

**Response (200):** `EnvironmentSnapshot` JSON (see `snapshot.schema.json`)
**Response (304):** Not Modified (snapshot unchanged)

The `ETag` response header should be cached and sent on subsequent requests.

### 3. `WebSocket /sdk/connect?apiKey=<key>&environment=<slug>`

Real-time snapshot delivery. The server sends the full `EnvironmentSnapshot` on connection and on every update.

**Protocol:**
- Connect via WebSocket (upgrade `https://` to `wss://`, `http://` to `ws://`)
- Server pushes `EnvironmentSnapshot` JSON as text messages
- On connection error, fall back to polling via `/sdk/snapshot`
- Reconnect with exponential backoff: `min(1000 * 2^attempts, 30000)` ms

### 4. `POST /sdk/evaluations`

Batched event delivery for evaluation tracking.

**Headers:**
- `Content-Type: application/json`
- `Authorization: Bearer <api_key>`

**Request:** `EvaluationBatchPayload` JSON (see `evaluation-batch.schema.json`)

**Behavior:**
- Fire-and-forget: SDKs should not retry failed deliveries
- Batch events and flush periodically (default: 30s) or when batch is full (default: 100 events)
- Use `keepalive: true` (or equivalent) during page unload for browser SDKs

## Evaluation Algorithm

See `../testdata/` for conformance test fixtures that define the exact evaluation behavior.

### Hash Function

The hash function is a DJB-variant using 32-bit signed integer arithmetic:

```
function hashString(str):
    hash = 0
    for each character c in str:
        hash = (hash << 5) - hash + charCode(c)
        hash = hash | 0  // truncate to 32-bit signed integer
    return abs(hash)
```

### Bucket Calculation

```
bucketKey = context[rollout.bucketContextKind][rollout.bucketAttributeKey]
seed = rollout.seed ?? ""
hashInput = "{flagKey}:{seed}:{bucketKey ?? 'anonymous'}"
bucketValue = hashString(hashInput) % 100000
```

Bucket values range from 0 to 99,999 (inclusive).

### Variation Selection

Rollout weights range from 0 to 100,000 (for 0.001% precision). Weights are cumulative:

```
cumulative = 0
for each variation in rollout.variations:
    cumulative += variation.weight
    if bucketValue < cumulative:
        return variation
return last variation (fallback)
```

### Evaluation Flow

1. If flag is disabled: return the `offVariationKey` variation with reason `{ type: "off" }`
2. Sort targets by `sortOrder` (ascending)
3. For each target, evaluate match:
   - **individual**: exact match on `contextKind.attributeKey == attributeValue`
   - **rule**: all conditions must match (AND logic)
   - **segment**: check excluded (deny) > included (allow) > conditions
4. If target matches: resolve variation (direct `variationKey` or `rollout`)
5. If no target matches: resolve default variation (`defaultRollout` or `defaultVariationKey`)
6. If nothing resolves: return `undefined` value with reason `{ type: "default" }`

### Gradual Rollout (Scheduled)

When a rollout has `schedule` and `startedAt`:
1. Calculate elapsed minutes since `startedAt`
2. If `startedAt` is in the future: use first step
3. Walk through schedule steps, accumulating `durationMinutes`
4. A step with `durationMinutes: 0` is the permanent final step
5. Use the active step's variations for bucket selection

### Condition Operators

| Operator | Types | Behavior |
|----------|-------|----------|
| `equals` | any | strict equality |
| `not_equals` | any | strict inequality |
| `contains` | string, array | substring or array includes |
| `not_contains` | string, array | negation of contains |
| `starts_with` | string | prefix match |
| `ends_with` | string | suffix match |
| `greater_than` | number | `>` comparison |
| `less_than` | number | `<` comparison |
| `greater_than_or_equal` | number | `>=` comparison |
| `less_than_or_equal` | number | `<=` comparison |
| `in` | array (value) | value array includes contextValue |
| `not_in` | array (value) | value array does not include contextValue |
| `exists` | any | contextValue is not null/undefined |
| `not_exists` | any | contextValue is null/undefined |

Type mismatches return `false` (except `not_contains` and `not_in` which return `true`).
