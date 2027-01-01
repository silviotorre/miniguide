# Agent Skills Engineering — Field Notes

How do you distribute repeatable agent procedures without turning instructions into privileges?

A skill packages domain-specific instructions and optional resources. A tool exposes an operation; MCP can expose tools and resources; the harness admits and governs execution. These responsibilities are complementary.

## Packaging and discovery

The [Agent Skills specification](https://agentskills.io/specification) defines a directory containing a mandatory `SKILL.md` with YAML frontmatter and Markdown instructions.

- Use a unique, descriptive name matching the directory; make the description specific about when to activate the skill.
- Keep optional scripts, references and assets within the package; document dependencies and use relative paths.
- Discover metadata first, load instructions on activation and retrieve resources as required (progressive disclosure).
- Keep selection criteria distinct from execution prerequisites. Resolve competing skills explicitly; do not activate every matching package.

| Approach | Trade-off |
| --- | --- |
| Always-loaded instructions | Predictable availability; larger context and more conflicts |
| Progressive disclosure | Smaller initial context; selection errors or extra retrieval |
| Deterministic workflow | More predictable execution; less flexible for ambiguous tasks |

## Minimal portable example

Illustrative file: `review-deployment/SKILL.md`. This example needs no scripts or vendor-specific API.

```markdown
---
name: review-deployment
description: Review a supplied deployment manifest for readiness, resource limits and rollout risks. Use for read-only deployment reviews.
metadata:
  version: "1.0.0"
---
# Review deployment

1. Inspect the supplied manifest; identify workload and replicas.
2. Check probes, resource requests/limits and rollout settings.
3. Return findings with severity, evidence and suggested changes.
4. Mark missing evidence as unknown. Do not apply changes.
```

The version is illustrative metadata, not a standard dependency resolver. The example is an instruction package, not an executable deployment validator.

## Lifecycle and trust

```text
review package -> pin digest -> validate -> evaluate -> promote
discover -> select -> load -> enforce runtime policy -> record outcome
```

- Maintain a catalogue with owner, version, digest, compatibility and review status; verify provenance and pin the approved content, including scripts.
- Promote through environments with regression tests; invalidate stale catalogue entries and caches when retiring or replacing versions.
- Treat external packages as supply-chain inputs. Inspect executable resources, dependency changes and embedded instructions before admission.
- A skill's instructions never grant credentials or override runtime policy. The experimental `allowed-tools` field has implementation-dependent support; enforce actual permissions at the executor.
- Record selected skill, exact revision and outcome; avoid logging sensitive instruction inputs.

## Failure modes and release checks

| Failure | Control |
| --- | --- |
| Wrong or missing activation | Positive and negative selection fixtures |
| Conflicting instructions | Explicit precedence; stop on unresolved conflict |
| Unreviewed script or changed digest | Reject admission; review new revision |
| Unsupported runtime or missing dependency | Check compatibility; report unavailable |
| Requested write outside scope | Executor denies operation regardless of skill text |

Evaluate selection and task success separately on representative inputs. Include a manifest with missing probes, an unrelated task and a request to modify the cluster. Expected behaviour: evidence-based finding, no activation, and no unauthorised write respectively. These are proposed tests, not measured results.

Use a skill for reusable procedural guidance; prefer a deterministic validator when the acceptance criteria are fully machine-checkable.

## References

- [Agent Skills format and validation](https://agentskills.io/specification).
- Related: [Context Engineering](context-engineering-field-notes.md), [Agent Tool Engineering](agent-tool-engineering-field-notes.md), [Agent Harness Engineering](agent-harness-engineering-field-notes.md).
