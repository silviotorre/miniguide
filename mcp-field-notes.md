# Model Context Protocol (MCP) — Field Notes

MCP is a JSON-RPC protocol between an AI application and external capabilities; it is **not** an authorisation boundary or an agent orchestration engine. Protocol baseline: **2026-07-28**.

## Roles and primitives

- **Host:** application owning user intent, server connections, consent and policy.
- **Client:** host-side protocol peer, typically one client per server connection or logical endpoint.
- **Server:** exposes **tools** (actions), **resources** (context) and **prompts** (templates).
- Discover with `server/discover` (server-supported versions/capabilities); enumerate with `tools/list`, `resources/list` and `prompts/list`.
- Invoke `tools/call`, `resources/read` or `prompts/get`; schema-valid input still needs authorisation at the executor.

## Modern request lifecycle

- For `2026-07-28`, every request declares its protocol version and client capabilities in `params._meta`; connection or process identity does **not** confer session state.
- Servers implement `server/discover`; clients may probe it before ordinary requests. Cache discover/list results only under their `ttlMs` and `cacheScope` contract.
- On old revisions (for example `2025-11-25`), negotiate the **legacy `initialize`** lifecycle instead. Do not mix the two eras.
- Standard transports: local **stdio** (newline-delimited JSON-RPC) and remote **Streamable HTTP** (POST; optional response-scoped SSE).
- Streamable HTTP mirrors method/name metadata in `Mcp-Method` / `Mcp-Name` headers; reject header/body mismatches.
- New results have `resultType: "complete"` or `"input_required"`. Multi Round-Trip Requests (MRTR) request further input without server-initiated RPC.
- Long-running work needs explicit handles; the optional Tasks extension is not a guarantee of transactional execution.

## Minimal discovery probe (illustrative JSON-RPC)

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "server/discover",
  "params": {"_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {"name": "ops-reader", "version": "1.0.0"},
    "io.modelcontextprotocol/clientCapabilities": {}
  }}
}
```

This is the **message body**, not a complete HTTP request. A real HTTP client must supply the required transport headers, authentication when needed, and error/version negotiation. Use an SDK for production interoperation.

## Trust boundaries and trade-offs

| Decision | Operational consequence |
|---|---|
| Local stdio vs remote HTTP | Process isolation and local credentials vs network exposure, authentication and gateway policy |
| Tools vs resources | Action authority vs contextual data; untrusted resource text must not become instructions |
| Discovery caching vs freshness | Lower latency but stale tool lists; respect private cache scope and grants |
| Protocol portability vs domain controls | Common wire contract, but approval, idempotency, tenant checks and audit remain host/server responsibilities |

## Production checklist

1. Bind principal, tenant, scope and token audience at the gateway/server; validate resource-specific permissions **on every invocation**. Never relay an upstream bearer token to a different audience.
2. Default to read-only tools. Require runtime-owned approval for mutations and stable operation IDs for retries; reconcile unknown outcomes.
3. Enforce schema limits, timeouts, response-size caps, egress restrictions and redaction. Treat tool descriptions, outputs and resource contents as untrusted.
4. Test expired/wrong-audience tokens, denied tools, mismatched HTTP headers, unsupported versions, stale cached discovery and disconnect-after-dispatch.
5. Propagate trace context carefully and audit tool outcomes without secrets. Cancellation is not rollback; a dropped HTTP stream can leave an uncertain side effect.

## Related notes and authoritative sources

- [Agent Tool Engineering](agent-tool-engineering-field-notes.md) — operation contracts and retry safety.
- [Agent Identity and Isolation](agent-identity-isolation-field-notes.md) — host-enforced security.
- [MCP 2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28) · [Architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) · [Transport bindings](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) · [Authorisation](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog).
