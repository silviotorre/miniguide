# Agentic Architecture Patterns — Field Notes

Choose the smallest control-flow model that meets the task quality, latency, cost and risk requirements. A deterministic workflow can contain probabilistic model calls.

## Pattern selection

| Pattern | Control flow | Use when | Main trade-off |
| --- | --- | --- | --- |
| Deterministic workflow | Host-defined steps and branches | Procedure and acceptance criteria are known | Predictable topology; limited adaptation |
| Agent loop | Model selects next action from allowed tools | Next step depends on observations | Flexible; variable cost and termination risk |
| ReAct | Interleave reasoning, action and observation | Investigation requires iterative evidence | Grounding opportunities; compounding errors |
| Planner-executor | Plan tasks, execute, validate and optionally replan | Dependencies or long tasks benefit from explicit plans | Inspectable plan; stale assumptions |
| Evaluator-optimizer | Generate, assess against rubric, revise | Quality is measurable and refinement helps | Extra latency; evaluator bias or cycling |

ReAct is a reasoning/action pattern within an agent loop, not a separate runtime requirement. A planner need not be a separate agent. Plans and evaluator scores never grant authorization.

## Decision criteria

- Start with a fixed workflow or single model call; compare task success against that baseline.
- Use dynamic control only when evidence shows fixed routing cannot handle meaningful variation.
- Prefer explicit plans when dependencies, review or partial recovery matter.
- Add an evaluator only with a calibrated rubric and measurable improvement; prefer deterministic checks where possible.
- Record quality, p95 latency, cost per accepted result and policy violations before promotion.

## Bounded example: read-only deployment diagnosis

Host supplies a deployment identifier and scoped tools for status, events and logs. The model proposes the next typed action; the host validates and executes it.

```text
deadline = now + 60s; max_steps = 5
for step in range(max_steps):
    if deadline reached or budget exhausted: return INCOMPLETE
    proposal = model(evidence, allowed_tools, remaining_budget)
    if proposal is FINAL:
        return validate_evidence(proposal) or INCOMPLETE
    if not authorized_read(proposal): return DENIED
    observation = execute_with_remaining_deadline(proposal)
    if observation failed: return INCOMPLETE
    evidence = append_bounded(evidence, observation)
return INCOMPLETE
```

Illustrative pseudocode, not an SDK contract. Enforce deadline and token/tool budgets on every call, including inference. Return evidence references and uncertainty; do not execute remediation.

## Failure modes and controls

- Repeated actions or no progress: detect repeated action/state pairs; stop or escalate.
- Stale plan: validate prerequisites before each step; cap replans and invalidate affected steps.
- Evaluator disagreement: use independent evidence, hard acceptance gates and a revision limit.
- Untrusted observations: treat tool output as data, not instructions; enforce tool policy outside the model.
- Unknown write outcome: reconcile before retry; require approval for sensitive mutations.
- Test budget exhaustion, invalid proposals, tool failures and false success claims.

See [Workload Model](agentic-workload-model-field-notes.md), [Orchestration](agent-orchestration-field-notes.md) and [Harness Engineering](agent-harness-engineering-field-notes.md).

References: [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents), [Anthropic — architecture patterns](https://claude.com/resources/guides/building-effective-ai-agents/common-architecture-patterns).
