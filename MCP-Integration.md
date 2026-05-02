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
| `headers` | object | (none) | Additional HTTP headers (e.g., auth) |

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
      "models": ["gemini-2.5-flash"]
    }
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `servers` | []string | (none) | MCP server names |
| `max_iterations` | int | `10` | Max tool call rounds per request |
| `auto_search` | bool | `false` | Search MCP before forwarding |
| `auto_save` | bool | `false` | Store responses to MCP |
| `search_tool` | string | (auto) | MCP tool name for auto-search |
| `save_tool` | string | (auto) | MCP tool name for auto-save |

## Tool Name Namespacing

MCP tools are injected with pattern `server__tool_name` to avoid collisions:

| MCP Server | MCP Tool | Injected Name |
|-------------|----------|--------------|
| `mempalace` | `mempalace_search` | `mempalace__mempalace_search` |
| `mempalace` | `add_drawer` | `mempalace__add_drawer` |
| `github` | `create_issue` | `github__create_issue` |

Non-MCP tool calls pass through unmodified.

## MCP Server Examples

### MemPalace

Run MemPalace MCP proxy:

```bash
pip install -e .
mcp proxy --port 6060
```

```json
{
  "mcp_servers": { "mempalace": { "url": "http://localhost:6060" } },
  "agents": {
    "build": {
      "mcp": { "servers": ["mempalace"], "auto_search": true, "auto_save": true }
    }
  }
}
```

### GitHub MCP Server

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

## Graceful Degradation

- **Server unreachable at startup**: Tools silently omitted, warning logged, request proceeds normally
- **Server down mid-session**: Keepalive detects dead connection, tool calls fail with error results
- **Timeout**: Each tool call has a 30s timeout, returns error result
- **Max iterations**: Configurable limit (default 10), last response replayed when exhausted

## See Also

- [[Configuration]] — MCP config section
- [[Architecture]] — MCP multi-turn tool flow
- [[Demo]] — Testing with MCP servers