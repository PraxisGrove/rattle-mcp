# rattle-mcp

Pure-Rattle Sans-I/O **JSON-RPC 2.0** and **Model Context Protocol (MCP)** message codec, streaming framer, and declarative tool/resource router for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`), powered by [`rattle-json`](https://github.com/PraxisGrove/rattle-json).

## Features

- **Full JSON-RPC 2.0 Wire Codec** — Handles single requests, notifications (`id` omitted), batch arrays, and standard error codes (`-32700`..`-32603`).
- **Dual Streaming Transport Framing (`McpFramer`)** — Decodes and encodes both `Content-Length` header-framed streams and newline-delimited JSON-RPC (`NDJSON`) streams, and plugs directly into Streamable HTTP endpoints.
- **Model Context Protocol Server Router (`McpServerCatalog`)** — Implements `initialize` capability negotiation (`2025-03-26` / `2024-11-05`), `ping`, `notifications/initialized`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, and `prompts/list`.

## Bazel Usage

```python
bazel_dep(name = "rattle_mcp", version = "0.1.0")
git_override(
    module_name = "rattle_mcp",
    remote = "https://github.com/PraxisGrove/rattle-mcp.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
