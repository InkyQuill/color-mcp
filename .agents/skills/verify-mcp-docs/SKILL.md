---
name: verify-mcp-docs
description: Verify Color MCP tool schemas and documentation examples against the local stdio server when tool names, arguments, output formatting, or client setup instructions change.
---

# Verify Color MCP documentation

Run the following from the repository root with Go 1.27.5 or newer and a POSIX
shell. Build and test the server before checking its stdio interface.

```bash
go build -o color-mcp .
go test ./...
```

Send one JSON-RPC message per line. Use the same process for initialization,
tool discovery, and the conversion call.

```bash
./color-mcp <<'EOF_RPC'
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"docs-check","version":"1"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/list"}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"convert_color","arguments":{"color":"rgb(255, 0, 0)","target_format":"oklch"}}}
EOF_RPC
```

1. Check that response 1 advertises tools and that the notification produces
   no response. Compare response 2 with the [tool reference](../../../README.md#mcp-tools):
   names, required arguments, property types, array item types, and format
   enums. Check option defaults in [main.go](../../../main.go).
2. Compare response 3 with the [quick start](../../../QUICKSTART.md#convert-your-first-color).
   For the remaining published examples, repeat the command with each
   documented JSON object as `params` on the last line. Check that replies
   have neither a top-level `error` nor `result.isError: true`. Compare the
   decoded `result.content[0].text` with the documented output, including
   numeric precision and alpha behavior. For batch results, compare entries
   within their groups regardless of order and inspect the `Errors` group
   even when the call itself succeeds.
3. Recheck relative links and heading anchors in the changed documents.
   Report the commands and any differences between the live schema, response
   text, and documentation. Update the topical document when behavior
   changes.
