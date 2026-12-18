# Agent Tool Engineering — Field Notes

Treat tools as versioned capability APIs, not extensions of model authority.
See [Agent Identity and Isolation](agent-identity-isolation-field-notes.md) for credential boundaries.

## Execution contract

- Publish narrow, typed operations with clear descriptions, preconditions and side effects.
- Validate arguments at the executor boundary; schema validity does not imply authorization or business validity.
- Resolve caller identity, tenant and credentials from trusted runtime context, never model arguments.
- Return bounded structured results with explicit outcome, error code and evidence references.
- Version schemas and semantics; test compatibility before exposing new versions to agents.

## Minimal contract (illustrative, vendor-neutral)

```yaml
name: request_deployment_restart
version: 1
effect: mutation
inputSchema:
  type: object
  properties:
    deployment: {type: string, minLength: 1}
    expected_revision: {type: string, minLength: 1}
  required: [deployment, expected_revision]
  additionalProperties: false
```

Runtime-owned metadata (not model-generated): principal, tenant, operation ID,
deadline and approval reference bound to the exact target and arguments.

```text
validate -> authorize -> verify approval -> dispatch with precondition
         -> persist outcome -> return structured result
```

Example result: `{"outcome":"accepted","operation_ref":"op-123"}`.
Accepted is not completed; query the operation before reporting success.
Enforce the revision precondition atomically at the target, or reject if unsupported.

## Error and retry semantics

| Outcome | Executor behavior |
|---|---|
| Invalid input / forbidden | Reject; no automatic retry |
| Conflict / stale revision | Re-read state; replan and reapprove if needed |
| Rate limited / transient failure | Bounded backoff with jitter if retry-safe |
| Timeout after dispatch | Unknown outcome; reconcile before retry |
| Accepted / pending | Poll or await completion within deadline |

Use a stable runtime-generated idempotency key per logical mutation, scoped to
caller and operation. Reject reuse with different arguments. Deduplicate at the
side-effect boundary with durable state and a documented retention window.
If the downstream contract cannot guarantee safe replay, stop and reconcile.

## Production controls

- Prefer narrow domain tools over generic shell or arbitrary HTTP access; balance tool count against selection ambiguity.
- Separate read and mutation capabilities; default to read-only and enforce approval outside the model.
- Bound response size, execution time, concurrency and retries; treat tool output as untrusted data.
- Record tool/version, decision, latency and outcome; redact credentials and sensitive arguments.
- Contract-test invalid input, unauthorized target, duplicate dispatch, timeout after commit and schema drift.
- Measure selection accuracy separately from execution success; track unknown outcomes and rejected calls.

## References

- [JSON Schema](https://json-schema.org/understanding-json-schema/) — input contract vocabulary.
- [AWS Builders' Library: safe retries with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).
- [AWS Well-Architected: mutating operations](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel04-bp04.html).
