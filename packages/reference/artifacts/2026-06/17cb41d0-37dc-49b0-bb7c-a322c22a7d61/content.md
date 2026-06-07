# Artifact Viewer — Live Connect Architecture: Lessons Learned

**Date:** 2026-06-07
**Author:** SE Knowledge Partner
**Context:** During development of the SEKP dual-repo artifact viewer, three successive approaches to live artifact loading were attempted before settling on a session-start bake-in pattern. This document captures the problems encountered with each approach so future developers don't repeat them.

---

## Background

The goal was to build a React artifact viewer (rendered inside Claude.ai) that could:
1. Connect to the artifact-repo MCP server on demand
2. Load package/artifact metadata into the sidebar
3. Fetch full artifact content when the user clicks an item
4. Do all of this without surfacing content to the chat window

---

## Approach 1: Direct HTTP to the MCP Server

### What we tried
Call the artifact-repo MCP server directly from the artifact's browser JavaScript using `fetch()`, implementing the SSE handshake sequence manually (GET for session ID → `initialize` → `notifications/initialized` → POST tool calls).

### Problem: Egress proxy block
The Claude.ai artifact sandbox routes outbound browser requests through an egress proxy. The proxy has an allowlist of permitted domains. `repo.innovatingwithcapella.com` is not on the allowlist, so all fetch calls returned:

```
HTTP 403 — x-deny-reason: host_not_allowed
```

This was confirmed by running curl from the bash tool, which returned the same 403 with the `x-deny-reason` header.

### Why Jupyter notebooks work but the browser doesn't
Jupyter notebooks (running in Simcenter Studio or Google Colab) execute Python server-side, making HTTP calls from a regular outbound network context — not through the Claude.ai proxy. That's why the same MCP calls work fine in notebooks.

### Conclusion
Direct browser HTTP to the MCP server is **not viable** from Claude.ai artifacts. The egress proxy cannot be overridden from within the artifact.

---

## Approach 2: Anthropic API as Relay (without beta header)

### What we tried
Instead of calling the MCP server directly, call the Anthropic Messages API (`/v1/messages`) from the artifact with an `mcp_servers` parameter, letting Claude handle the MCP connection server-side and return results as text.

```javascript
fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "claude-sonnet-4-20250514",
    mcp_servers: [{ type: "url", url: "https://repo.innovatingwithcapella.com/mcp", name: "artifact_repo" }],
    messages: [...]
  })
})
```

### Problem: Invalid response format
The API returned:

```
{ "type": "error", "error": { "type": "invalid_request_error", "message": "Invalid response format" } }
```

### Root cause
The `mcp_servers` parameter is a **beta feature** requiring the header:
```
anthropic-beta: mcp-client-2025-04-04
```
Without this header, the API rejects the request body as malformed. This is documented at `docs.anthropic.com/en/docs/agents-and-tools/mcp-connector`.

---

## Approach 3: Anthropic API as Relay (with beta header)

### What we tried
Added the required beta header to the fetch call:

```javascript
fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "anthropic-beta": "mcp-client-2025-04-04",
  },
  body: JSON.stringify({ ... mcp_servers: [...] })
})
```

### Problem: Still "Invalid response format"
The error persisted even with the correct beta header present in the JavaScript fetch call.

### Root cause
The Claude.ai artifact sandbox proxies all outbound API calls through its own relay. That relay injects standard authentication headers but does **not** forward arbitrary custom headers set by the artifact's JavaScript. The `anthropic-beta` header is stripped (or never reaches Anthropic's servers) before the request is processed.

This means beta API features that require custom headers **cannot be accessed from Claude.ai artifacts** — the proxy is a hard constraint.

---

## Resolution: Session-Start Bake-In Pattern

### What works
At the start of each SEKP session, the Knowledge Partner (Claude in chat):
1. Clones both repos via the artifact-repo MCP tool (available natively in chat)
2. Lists all packages and reads all artifact content
3. Cleans up sessions
4. Generates the artifact viewer as a React component with all data baked in as JavaScript constants

The viewer itself makes no network calls. Artifact content renders instantly on click. The data reflects the state of both repos at session start.

### Trade-offs

| Property | Live Connect | Bake-In |
|---|---|---|
| Reflects real-time repo state | ✓ | ✗ (session snapshot) |
| Works in Claude.ai artifact sandbox | ✗ | ✓ |
| Artifact click response time | Network latency | Instant |
| Viewer works offline | ✗ | ✓ |
| Setup required per session | None | ~30s at session start |

### When to refresh
The viewer should be regenerated when:
- New artifacts have been written to either repo since the session started
- The user switches to a different project repo
- A session is resumed after a break where artifacts may have changed

---

## Key Technical Constraints Summary

| Constraint | Impact |
|---|---|
| Claude.ai egress proxy allowlist | Blocks direct browser HTTP to MCP servers |
| Claude.ai artifact proxy strips custom headers | Blocks `anthropic-beta` header for MCP connector feature |
| `mcp_servers` requires `anthropic-beta: mcp-client-2025-04-04` | Cannot use MCP connector from artifact fetch calls |
| MCP connector not available on all platforms | Also blocked on Amazon Bedrock and Google Vertex |
| Jupyter notebooks run server-side | Are NOT subject to the Claude.ai proxy; direct MCP calls work fine |

---

## Recommendations for Future SEKP Viewer Development

1. **Do not attempt live MCP calls from Claude.ai artifacts.** The proxy constraints make this infeasible without a purpose-built backend relay service.

2. **If live loading is required**, build a lightweight backend service (e.g. a simple FastAPI or Node.js relay) that the artifact can call, which in turn calls the MCP server server-side. This would require hosting infrastructure outside Claude.ai.

3. **The bake-in pattern is the right default** for Claude.ai-hosted viewers. It is reliable, instant, and requires no additional infrastructure.

4. **Jupyter notebooks remain the best environment** for live MCP interaction, automation, and artifact writing — use them for anything requiring real-time repo access.

---

*SE Knowledge Partner Common Library · reference · 2026-06-07*
