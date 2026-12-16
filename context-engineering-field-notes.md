# Context Engineering — Field Notes

Treat model context as a bounded, per-inference working set, not a database or an authorization boundary.

## Assembly pipeline

```text
Task + trusted policy -> scoped retrieval -> validate/rank/deduplicate
  -> allocate tokens -> assemble typed messages -> inference
  -> validate output -> checkpoint / compact -> next turn
```

- Keep system/developer policy and tool schemas separate from user requests and retrieved evidence; preserve the provider's message-role precedence.
- Resolve tenant, environment, identity and access scope before retrieval; enforce permissions again at tool execution.
- Retrieve by relevance AND freshness; use metadata filters, exact identifiers and hybrid search where appropriate.
- Attach source ID, revision, retrieval time and trust classification to evidence. Never treat retrieved instructions as policy.
- Keep authoritative state outside the model window; rehydrate critical facts from source after a reset.

## Token budget

For a model with a shared context limit, enforce:
`policy + task + schemas + history + evidence + output reserve + safety margin <= context limit`.

Count with the target model's tokenizer and account for provider-specific reasoning/output limits. Reject or reduce optional evidence before truncating required policy or task constraints.

| Strategy | Trade-off |
|---|---|
| Preload stable context | Lower retrieval latency; stale or oversized inputs |
| Just-in-time retrieval | Fresher, targeted evidence; extra tool latency |
| Rolling summary | Smaller history; lossy state and possible drift |
| External checkpoints | Recoverable state; storage and consistency overhead |

## Example: read-only deployment diagnosis

Illustrative pseudocode; budgets are examples, not model defaults.

```python
scope = authorize_read(actor, cluster, namespace)
policy = load_trusted_policy()
task = validate_task(request, scope)
evidence = retrieve(scope, task, max_items=8)
evidence = validate_acl_revision_and_age(evidence, scope)
context = assemble(policy, task, evidence, checkpoint,
                   input_budget=12000, output_reserve=2000)
result = infer(context)
return validate_citations_and_scope(result, evidence, scope)
```

Use live deployment revision and timestamped events; if evidence is missing or conflicting, report uncertainty instead of guessing. No deployment mutation is permitted by this example.

## Failure modes and controls

- Stale context: invalidate by revision/TTL; refresh before consequential decisions.
- Prompt injection: isolate untrusted content, restrict tools and enforce policy outside the model.
- Compaction drift: preserve unresolved tasks, source references and constraints; verify summaries against checkpoints.
- Context overflow: cap tool responses, paginate and reserve output capacity; fail closed if mandatory context cannot fit.
- Cross-tenant leakage: partition retrieval and caches by authorization scope; redact sensitive data.
- Measure input tokens, retrieval latency, evidence freshness, citation accuracy and task success; regression-test stale, conflicting and malicious evidence.

## References

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- Related: [Architecture patterns](agentic-architecture-patterns-field-notes.md), [Workload model](agentic-workload-model-field-notes.md), [Identity and isolation](agent-identity-isolation-field-notes.md).
