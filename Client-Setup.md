# Client Setup

Nenya works as a transparent OpenAI-compatible proxy. Point your AI coding client's local endpoint at Nenya to get secret redaction, multi-provider routing, and fallback chains.

## OpenCode

Configure OpenCode to use Nenya as the local endpoint:

```json
{
  "provider": {
    "api_key": "your-nenya-client-token",
    "model": "gemini-2.5-flash",
    "base_url": "http://localhost:8080/v1"
  }
}
```

Or use an agent name as the model for agent-based routing:

```json
{
  "provider": {
    "api_key": "your-nenya-client-token",
    "model": "build",
    "base_url": "http://localhost:8080/v1"
  }
}
```

All OpenCode features work through Nenya — chat, agent mode, context management. The gateway handles SSE streaming transparently.

### Non-Streaming Support

Nenya supports both `stream: false` (default, per OpenAI spec) and `stream: true` for streaming responses. When `stream: false`, the gateway buffers the upstream response into a complete JSON object before returning it to the client. Response routing is determined by the upstream `Content-Type` header — `text/event-stream` responses go through the streaming pipeline, while standard JSON responses go through the non-streaming path.

## Cursor

Configure Cursor to point at Nenya:

1. Open Cursor Settings → Models → OpenAI-compatible
2. Set **API endpoint**: `http://localhost:8080/v1/chat/completions`
3. Set **API key**: Your Nenya `client_token`
4. Set **Model**: An agent name (e.g., `build`) or a specific model ID (e.g., `gemini-2.5-flash`)

All Cursor features work through Nenya: Chat, Agent, Composer (Cmd+K), and Tab autocomplete. The gateway integrates transparently with Cursor's existing model provider system — Cursor sees it as just another OpenAI-compatible endpoint.

### Override Model

You can set the model override in `.cursorrules`:

```
You are an AI coding assistant. Your model is served through Nenya.
```

## Other Clients

Any client that supports OpenAI-compatible chat completions can use Nenya:

| Client | Base URL | Notes |
|--------|----------|-------|
| OpenCode | `http://localhost:8080/v1` | Full support |
| Cursor | `http://localhost:8080/v1/chat/completions` | Full support |
| Aider | `--openai-api-base http://localhost:8080/v1` | Use `--model` for agent name |
| Continue | `http://localhost:8080/v1` | OpenAI-compatible provider |
| Any OpenAI client | `http://localhost:8080/v1` | Bearer token auth |

## Authentication

All `/v1/*` and `/proxy/*` endpoints require `Authorization: Bearer <client_token>` where `client_token` is defined in your secrets configuration. Set this as the API key in your client.

## Agent-Based Routing

When your client sends a request with `model: "agent-name"`, Nenya resolves the agent and routes through its model list (with fallback chain and circuit breaker). This means you can define complex routing strategies on the gateway side and keep your client configuration simple.

See [[Configuration]] for agent definitions and [[Routing]] for fallback strategies.