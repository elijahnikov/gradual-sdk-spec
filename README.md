# Gradual SDK Spec

Shared protocol specification, JSON schemas, and conformance test fixtures for all Gradual SDK implementations.

## Repo Structure

```
spec/
  protocol.md                    # Full protocol specification (endpoints, auth, algorithms)
  snapshot.schema.json            # EnvironmentSnapshot JSON Schema
  evaluation-context.schema.json  # Evaluation context JSON Schema
  evaluation-result.schema.json   # Evaluation result JSON Schema
  evaluation-batch.schema.json    # Evaluation batch payload JSON Schema

testdata/
  hash/
    hash-vectors.json             # Hash function conformance vectors
  evaluator/
    00-disabled-flag.json         # Disabled flag returns off variation
    01-default-variation.json     # Default variation resolution
    02-individual-targeting.json  # Individual target matching
    03-rule-operators.json        # Condition operator behavior
    04-segment-targeting.json     # Segment-based targeting
    05-target-priority.json       # Target sort-order priority
    06-percentage-rollout.json    # Deterministic percentage rollout
    07-gradual-rollout.json       # Scheduled gradual rollout
    08-edge-cases.json            # Edge cases and error handling
```

## How SDKs Consume the Fixtures

Each SDK repo clones this spec repo as a sibling directory:

```
code/
  gradual-sdk-spec/    # this repo
  gradual-js/          # JS SDK
  gradual-python/      # Python SDK
```

In your SDK test suite, load the JSON fixture files from `../gradual-sdk-spec/testdata/`, parse them, and iterate over each test case. Every evaluator fixture has this structure:

```json
{
  "description": "...",
  "tests": [
    {
      "name": "test case name",
      "flag": { },
      "context": { },
      "segments": { },
      "expected": { "value": ..., "variationKey": "...", "reasons": [...] }
    }
  ]
}
```

For each test, pass `flag`, `context`, and `segments` into your evaluator and assert that the result matches `expected`.

For hash conformance, load `testdata/hash/hash-vectors.json` and verify that `hashString(input)` returns the expected `hash` and that `hash % 100000` equals `bucket`.

## Hash Function

The hash is a DJB-variant using 32-bit signed integer arithmetic:

```
function hashString(str):
    hash = 0
    for each character c in str:
        hash = (hash << 5) - hash + charCode(c)
        hash = hash | 0   // truncate to 32-bit signed integer
    return abs(hash)
```

The bucket value is `hashString(input) % 100000`, producing a range of 0 to 99,999.

The hash input for rollouts is formatted as `"{flagKey}:{seed}:{bucketKey}"` where `seed` defaults to empty string and `bucketKey` defaults to `"anonymous"` if the attribute is missing.

## Evaluation Algorithm

High-level flow:

1. **Disabled flag** -- If `flag.enabled` is false, return the `offVariationKey` variation with reason `{ type: "off" }`.
2. **Target matching** -- Sort `flag.targets` by `sortOrder` ascending. For each target:
   - `individual`: exact match on `contextKind.attributeKey == attributeValue`
   - `rule`: all conditions must match (AND logic); each condition uses an operator (equals, contains, in, etc.)
   - `segment`: look up segment by key, then check excluded list (deny) > included list (allow) > conditions
3. **Resolve matched target** -- Use the target's `variationKey` directly, or resolve via its `rollout` (deterministic bucketing).
4. **Default fallback** -- If no target matches, use `defaultRollout` or `defaultVariationKey`.
5. **Final fallback** -- If nothing resolves, return `undefined` with reason `{ type: "default" }`.

For percentage rollouts, cumulative weights (0--100,000 scale) determine which variation a bucket value falls into.

For gradual (scheduled) rollouts, walk the schedule steps by accumulating `durationMinutes` from `startedAt` to find the active step, then use that step's variations for bucketing.

## Adding New Test Cases

1. Choose the appropriate file in `testdata/evaluator/` or create a new numbered file if it covers a distinct category.
2. Add a new entry to the `tests` array with `name`, `flag`, `context`, `segments`, and `expected`.
3. Compute the expected values by hand or by running against a known-good SDK implementation.
4. For hash vectors, add entries to `testdata/hash/hash-vectors.json` with `input`, `hash`, and `bucket`.
5. Run CI to verify all JSON files still parse correctly.
