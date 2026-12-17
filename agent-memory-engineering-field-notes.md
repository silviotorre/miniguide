# Agent Memory Engineering — Field Notes

Memory is external, governed state. Model context is a temporary projection of that state, not its source of truth.

## Memory model

| Kind | Purpose | Typical implementation |
|---|---|---|
| Working | Current task, intermediate observations | Bounded context and run state |
| Episodic | Prior events and outcomes | Timestamped event records |
| Semantic | Reusable facts and preferences | Versioned documents or structured records |
| Persistent | Durability across restarts or sessions | Database, object store or durable checkpoint |

Persistence is a lifecycle property, not a mutually exclusive cognitive category. Keep execution checkpoints separate from reusable knowledge and audit records.

## Read/write lifecycle

```text
Observation -> candidate -> classify / validate / authorize
  -> versioned store -> scoped retrieval -> freshness check
  -> bounded context -> inference
```

- Store provenance, tenant/subject, purpose, sensitivity, revision, observation time and expiry with each record.
- Treat model-generated summaries as derived evidence; never silently promote them to verified facts.
- Apply write policy outside the model: allowlisted record types, schema validation, deduplication and approval for sensitive or consequential updates.
- Use optimistic concurrency or transactional updates to avoid lost writes; keep supersession explicit.
- Authorize reads before ranking, then filter expired or superseded records. Recheck live sources for consequential decisions.
- Keep instructions and permissions in trusted configuration, not in mutable retrieved memory.

## Example: deployment diagnosis

Illustrative pseudocode; prior incidents suggest hypotheses, not current cluster state.

```python
scope = authorize(actor, tenant, service, purpose="diagnosis")
past = memory.search(scope, query, limit=5)
past = validate_scope_revision_expiry(past, scope)
live = read_current_deployment(scope)
result = diagnose(live, historical_hints=past)
candidate = extract_verified_outcome(result, live)
if write_policy.allows(scope, candidate):
    memory.upsert(scope, candidate, expected_revision=candidate.base_revision)
```

If evidence conflicts, prefer the authoritative current source and flag the historical record for review. No deployment mutation is implied.

## Storage and retention trade-offs

- Structured stores support exact lookup, constraints and updates; vector indexes support approximate relevance but do not establish truth or authorization.
- Append-only events preserve history but increase retention cost; materialized summaries reduce read cost at the expense of possible information loss.
- Define TTLs by purpose and data class; propagate correction/deletion to indexes, caches and derived summaries. Handle backups under an explicit retention and restoration policy.
- Encrypt data, isolate tenants, minimize personal data and keep credentials out of memory.

## Failure modes and controls

- Poisoning: validate provenance and content; quarantine suspicious writes and treat retrieved text as untrusted.
- Staleness: enforce expiry and revision checks; test contradictory and superseded facts.
- Leakage: test cross-tenant retrieval, cache isolation and deletion propagation.
- Growth: cap writes, retrieval count and token budgets; monitor storage and retrieval latency.
- Measure retrieval precision, stale-hit rate, rejected writes and correction/deletion completion; avoid logging sensitive payloads.

## References

- [LangGraph state design](https://docs.langchain.com/oss/javascript/langgraph/thinking-in-langgraph) — external state and checkpointing.
- [Deep Agents overview](https://docs.langchain.com/oss/javascript/deepagents/overview) — persistent memory across threads.
- Related: [Context engineering](context-engineering-field-notes.md), [Identity and isolation](agent-identity-isolation-field-notes.md).
