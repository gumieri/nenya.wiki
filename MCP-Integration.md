# MCP Integration

Nenya integrates with external MCP (Model Context Protocol) servers to give AI agents access to external tools. When configured, agents can discover, inject, and execute MCP tools transparently.

## How It Works

```
Client Request (model: "build")
  │
  ├─ Resolve agent → "build" has MCP servers configured
  ├─ MCP Tool Discovery (at startup)
  │   └─ Connect to MCP servers via HTTP+SSE, list all available tools
  ├─ MCP Tool Injection (per-request)
  │   └─ Transform MCP tools into OpenAI function tools, inject into request
  ├─ MCP Auto-Search (optional, per-request)
  │   └─ Query MCP server for relevant context, inject as system message
  ├─ Content Pipeline (redaction, compaction, etc.)
  ├─ Forward to upstream with MCP tools → buffer SSE response
  ├─ Inspect buffered response:
  │   ├─ No tool_calls → replay to client
  │   ├─ MCP tool_calls → execute via MCP client, append results, re-send
  │   └─ Max iterations → replay last response
  ├─ Stream response to client
  └─ MCP Auto-Save (optional, async)
      └─ Store assistant response to MCP server (best-effort)
```

## Server Configuration

```json
{
  "mcp_servers": {
    "mempalace": {
      "url": "http://localhost:6060",
      "timeout": 30,
      "keep_alive_interval": 4,
      "headers": {}
    }
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | string | (required) | URL of the MCP HTTP+SSE proxy |
| `timeout` | int | `30` | Per-tool-call timeout in seconds |
| `keep_alive_interval` | int | `4` | SSE keepalive ping interval in seconds |
| `headers` | object | (none) | Additional HTTP headers (e.g., auth). Values may embed `{secret:<path>}` references (NENYA-372 — fail-closed resolution; see [[Configuration]]) |
| `transport` | string | `"sse"` | `"sse"` (legacy HTTP+SSE), `"streamable"` (MCP Streamable HTTP), or `"auto"` (probe Streamable, fall back to legacy SSE once — NENYA-369) |
| `instructions` | string | — | Server-specific tool-prompt instructions (NENYA-371; precedence over server-provided, under agent instructions) |
| `trust_instructions` | bool | `false` | Trust this server's own initialize-result instructions verbatim |
| `allowed_hosts` | []string | `[]` | `mcp_guard` URL-policy exceptions for this server |

Agent-side (`agents.<name>.mcp`): `stream_through` (default off, NENYA-370) — upstream frames reach the client as they arrive instead of being withheld until the loop ends; `instructions` — the top of the tool-prompt instruction precedence chain.

## Agent Configuration

```json
{
  "agents": {
    "build": {
      "strategy": "fallback",
      "mcp": {
        "servers": ["mempalace"],
        "max_iterations": 10,
        "auto_search": true,
        "auto_save": true
      },
      "models": ["gemini-3-flash"]
    }
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `servers` | []string | (none) | MCP server names from the top-level `mcp_servers` config |
| `max_iterations` | int | `10` | Maximum MCP tool call rounds per request |
| `auto_search` | bool | `false` | Search MCP before forwarding |
| `auto_save` | bool | `false` | Store responses to MCP |
| `search_tool` | string | (auto) | MCP tool name for auto-search. Auto-discovers a tool prefixed with `search` if not set. |
| `save_tool` | string | (auto) | MCP tool name for auto-save. Auto-discovers a tool prefixed with `add` or `save` if not set. |

## Auto-Search and Auto-Save Conventions

| Feature | Config Field | Auto-Discovery | Arguments |
|---------|-------------|----------------|-----------|
| `auto_search` | `search_tool` | Any tool name containing `search` | `{"query": <string>, "limit": 5}` |
| `auto_save` | `save_tool` | Any tool name containing `add`, then `save` | `{"wing": <agent>, "room": "conversation", "content": <string>, "added_by": "nenya"}` |

If not set, Nenya scans the server's tool list for names containing the prefix substring.

For **multi-server agents**:
- `auto_search` uses the first server that returns a non-empty result
- `auto_save` uses the first server with a matching tool

## MCP Tool Discovery (At Startup)

1. Nenya reads `mcp_servers` from config
2. For each server, creates an MCP client and connects via HTTP+SSE
3. Sends `initialize` + `notifications/initialized` handshake
4. Calls `tools/list` to discover all available tools
5. Builds a `ToolRegistry` mapping `server__tool` → MCP tool details
6. If a server is unreachable, its tools are silently omitted (warning logged)

## Tool Injection (Per-Request)

1. Nenya checks if the resolved agent has an `mcp` configuration
2. For each referenced server, transforms MCP tools into OpenAI function tool format
3. Tools are namespaced as `server__tool_name` (e.g., `memory__memory_search`)
4. Tools are appended to the request's existing `tools[]` array
5. A system prompt is injected instructing the LLM to use the MCP tools for memory/knowledge retrieval
6. The `prefix_cache.stable_tools` optimization sorts all tools (including MCP) for deterministic ordering

## Multi-Turn Tool Execution (Per-Request)

1. The upstream response is buffered completely in memory (not streamed to client)
2. The buffered SSE is parsed for `tool_calls` in the response
3. The assistant message (with `tool_calls` or content) is reconstructed from the buffered stream
4. Tool calls are partitioned into MCP tools vs client tools:
   - **MCP tools**: Executed locally via the MCP client (parallel)
   - **Client tools**: Passed through to the client unmodified
5. The reconstructed assistant message is appended to the messages array
6. MCP tool results are appended as `tool` role messages after the assistant message
7. Appended tool results are re-scanned through the deterministic security interceptors before each re-dispatch (redact / entropy / tier-1 injection — NENYA-136; the token-economy stages and the tier-2 escalator do not re-run mid-conversation)
8. The request is re-sent to the upstream
9. This loops until: content response, client-only tools, or max iterations reached

## Streaming Argument Accumulation

MCP tool call arguments are streamed incrementally by the upstream LLM. Nenya accumulates argument fragments across SSE chunks using the tool call's `index` field, then parses the complete JSON when building the final tool call.

## Running an MCP Server

MCP servers run behind an HTTP+SSE proxy. Nenya connects to the proxy via:
- `GET /sse` — SSE connection for receiving the session endpoint
- `POST /message` — JSON-RPC 2.0 endpoint for tool calls

## Transport Details

Nenya connects to MCP servers via HTTP+SSE. Two transport modes are supported:

### Direct Mode (HTTP 200)

The MCP server returns JSON-RPC responses directly in the POST response body with `HTTP 200`. Simpler mode used by some MCP implementations.

### Proxy Mode (HTTP 202 + SSE)

The `mcp-proxy` (from `@modelcontextprotocol/sdk`) uses a different pattern:
1. `GET /sse` — Opens a long-lived SSE connection. Returns an `endpoint` event with the session URL (e.g., `/messages?sessionId=UUID`).
2. `POST /messages?sessionId=...` — Returns `HTTP 202 Accepted` with body `Accepted`. The actual JSON-RPC response arrives via the SSE stream as an `event: message`.
3. The SSE connection must remain open for the session to stay alive. Closing the SSE connection destroys the session.

Nenya handles both modes transparently. If the POST returns 202, it waits for the response on the SSE event dispatch channel. If the POST returns 200, it parses the body directly.

## Tool Name Namespacing

MCP tools are injected with pattern `server__tool_name` to avoid collisions:

| MCP Server | MCP Tool | Injected Name |
|-------------|----------|--------------|
| `memory` | `memory_search` | `memory__memory_search` |
| `memory` | `add_entry` | `memory__add_entry` |
| `github` | `create_issue` | `github__create_issue` |

Non-MCP tool calls pass through unmodified.

Names are hygienic (NENYA-172): the `server__tool` name is charset-sanitized to the provider function-name set, capped at the strictest provider limit (64 characters) with a deterministic digest suffix so two long names cannot collide after truncation, and a name already claimed by a different server/tool pair gets a deterministic disambiguating suffix. A reload of the same server keeps its names, so the request prefix does not churn.

**Tool-definition integrity digests (v0.23.0, NENYA-487):** `mcp_servers.<name>.tool_digests` pins a server's advertised definitions — tool name → SHA-256 over the modeled definition (name, description, full input schema). The live catalog is re-verified at EVERY injection, so a definition that drifted between discovery and a later turn (server compromise, buggy deploy, transport tampering) is never forwarded: `digest_action: drop` (default) removes the mismatching tool, `drop_all` refuses the server's whole set, a compute failure drops (fail closed), and tools without a configured digest pass (opt-in per tool). Mismatches WARN and count in `nenya_mcp_tool_digest_mismatch_total{server, action}`; a call to a dropped tool gets the designed `[unavailable tool]` refusal.

**Trace context (v0.23.0, NENYA-488):** upstream MCP requests — the JSON-RPC POST on both transports and the legacy SSE handshake — carry the W3C `traceparent` of the gateway-rooted trace (`upstream.mcp_loop`), so the MCP server's server-side leg joins the trace. Untraced deployments stamp no header.

Discovered tool schemas are sanitized for cross-provider transport (NENYA-172): the `inputSchema` is decoded without loss and normalized before injection — dialect/meta keywords (`$schema`, `$id`, `$comment`, …) and the `$defs` table are dropped, local `$ref` pointers are inlined (cycle-capped; unresolvable → empty schema), bare boolean subschemas widened (a `false` `additionalProperties` preserved), the declared `type` lowercased and inferred from `properties`/`items` when absent, non-compiling or Unicode-property regexes dropped, NUL/C0 controls stripped. A parameterless tool gets `{"type":"object","properties":{}}`; the root is always an object (tool arguments are JSON objects and providers require it). The walker visits every subschema position with depth/node/property caps, so a hostile schema cannot become a sanitizer-caused 400, an unbounded body, or a CPU blowup. The argument guard (below) still enforces only its documented subset and fails closed when a declaration nests deeper than its own cap.

## MCP Server Examples

### Memory Server (example)

Any MCP server exposing a search/save tool pair works. Example with a generic memory server proxied over HTTP:

```bash
mcp-proxy --port 6060 -- memory-server
```

```json
{
  "mcp_servers": {
    "memory": { "url": "http://localhost:6060" }
  },
  "agents": {
    "build": {
      "mcp": { "servers": ["memory"], "auto_search": true, "auto_save": true }
    }
  }
}
```

The example server exposes tools like `memory_search` and `add_entry`. Nenya auto-discovers them by scanning tool names for `search` and `add`/`save` substrings.

### mem0

[mem0](https://github.com/mem0ai/mem0) provides long-term AI memory:

```bash
pip install mem0ai mcp-proxy
mcp-proxy --port 8081 -- mem0-mcp-server
```

```json
{
  "mcp_servers": {
    "mem0": {
      "url": "http://localhost:8081",
      "headers": { "Authorization": "Bearer your-mem0-api-key" }
    }
  }
}
```

Set `search_tool` and `save_tool` explicitly when using non-MemPalace servers:

```json
{
  "agents": {
    "build": {
      "mcp": {
        "servers": ["mem0"],
        "auto_search": true,
        "auto_save": true,
        "search_tool": "mem0_search",
        "save_tool": "mem0_add"
      }
    }
  }
}
```

### GitHub MCP Server

The official [GitHub MCP Server](https://github.com/github/github-mcp-server) provides GitHub API access:

```bash
npx -y @modelcontextprotocol/server-github
```

```json
{
  "mcp_servers": {
    "github": {
      "url": "http://localhost:3001",
      "headers": { "Authorization": "Bearer ghp_..." }
    }
  },
  "agents": {
    "build": { "mcp": { "servers": ["github"], "max_iterations": 5 } }
  }
}
```

### Combining Multiple Servers

Agents can reference multiple MCP servers. Tools from all servers are injected simultaneously:

```json
{
  "mcp_servers": {
    "mempalace": { "url": "http://localhost:6060" },
    "github": { "url": "http://localhost:3001", "headers": { "Authorization": "Bearer ghp_..." } }
  },
  "agents": {
    "build": {
      "mcp": {
        "servers": ["mempalace", "github"],
        "auto_search": true,
        "auto_save": true
      }
    }
  }
}
```

## Upstream OAuth (`oauth`)

MCP servers behind an OAuth 2.0 authorization server are supported since v0.22.0 via `mcp_servers.<name>.oauth`: authorization-code flow with RFC 8414 discovery, RFC 7636 PKCE, and RFC 7591 dynamic registration (leave `client_id` empty), tokens held in an AES-256-GCM sealed store (`token_store_path` + `seal_key` secret reference — never inline key material; atomic 0600 writes, whole-file authenticated). The flow runs OUT of the boot-critical path: the gateway starts and serves non-OAuth servers while grants are still authorizing; refreshes run single-flight (one flight per grant, interned store), a dead sibling's grant slot is re-claimed, re-probes are bounded with honest caps, and requests surface `needs_auth` after a fenced refresh instead of hanging. RFC 9728 protected-resource discovery (401 + `WWW-Authenticate`) is not implemented — the authorization server must be colocated with the MCP server. Field table in [[Configuration]]. Since v0.23.0 (NENYA-485) the refresh failure handling tolerates the legacy `code` error spelling some providers return, fences the grant on `invalid_scope` exactly like `invalid_grant` (re-authorization is the only recovery), and counts fence-path persistence failures — `Client.Initialize` WARNs when a session carries unresolved fence-persist debt, so a shutdown that raced a rotation is visible at the next connect instead of silent.

## Security Considerations

The full anti-poisoning stack (input interceptors, MCP argument guard, output
egress controls, canary tripwires) is documented in [[Injection Defense]].

- MCP servers run on the local network. Ensure they are trusted before connecting.
- The `headers` field allows passing authentication to MCP proxies that require it.
- Tool call arguments are guarded before dispatch (`governance.mcp_guard`, default enabled): validated against the tool's declared `inputSchema` (minimal validator: `type`, `enum`, `required`, `properties`, `items`; unknown keywords ignored), size-capped (`max_arg_bytes`, default 1 MiB), and URL-checked (NENYA-147: every whitespace-separated token is a candidate — a URL embedded in a command line or flag assignment is seen; any `scheme://` and the scheme-relative `//host` form are accepted; `deny_private` rejects private/loopback/link-local/CGNAT/NAT64 hosts in every spelling including the legacy integer IPv4 forms and IPv6 zone identifiers, plus localhost variants and `.internal`/`.local` suffixes; a scheme-less token is judged when destination-shaped — an IP literal anywhere, or a special-use name with an explicit port/path — so prose mentioning `printer.local` is not rejected; per-server `allowed_hosts` grants exceptions). Rejections return a structured error result to the model (the loop can correct and retry) — the client response is unaffected. This applies to Nenya-managed MCP servers only; client-side MCP setups (opencode/crush) talk to their servers directly, and their tool results transit Nenya as message history covered by spotlighting and injection detection. Limitations: the check is string-only — DNS names that resolve to private addresses, and DNS rebinding between check and fetch, are not detected.
- MCP server responses (tool results) are injected into the LLM conversation as tool messages. When `governance.spotlight.enabled` is set, results are enveloped in `<untrusted-content>` provenance tags and size-capped (`max_tool_result_bytes`, default 512 KiB), and tool descriptions are marked untrusted. Without spotlighting, results are injected unmodified.
- Timeout values prevent hanging connections to slow MCP servers.

## Graceful Degradation

MCP integration follows the same best-effort philosophy as the rest of Nenya:

- **Server unreachable at startup**: Tools from that server are silently omitted. A warning is logged. The request proceeds normally without those tools.
- **Server goes down mid-session**: The keepalive ping detects the dead connection and marks the transport as not-ready — and since v0.22.0 the server's LAST-KNOWN catalog keeps serving (marked `stale` in `/statsz`, counted in `nenya_mcp_stale_catalog_serves_total{server}`): tool declarations stay injected so the conversation keeps its tool surface, and the next tool call lazily reconnects through the client's single-flight session recovery. A reconnect whose handshake answers 404/410 provably removes the endpoint — a permanent gone mark, discovery and the injection site both record unavailability, and selection fails closed with `503 error_kind=mcp_unavailable` (a removed URL is never retried forever). The mark latches until reload/SIGHUP.
- **Timeout**: Each MCP tool call has a configurable timeout (default 30s per-server). Timeouts return error results.
- **Max iterations**: The multi-turn loop has a configurable max iteration count (default 10). When exhausted, the last buffered response is replayed to the client.
- **No MCP configured**: Zero overhead — no allocation, no goroutine, no tool injection.
- **Argument policy rejection**: A call whose arguments fail the guard (schema, size cap, URL policy) is returned to the model as an error tool result; auto-search rejections surface as a failed search and auto-save rejections fall back to the next server. The client response is unaffected.

## See Also

- [[Configuration]] — MCP config section
- [[Architecture]] — MCP multi-turn tool flow
- [[Demo]] — Testing with MCP servers