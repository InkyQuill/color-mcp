# Quick start

## Build the server

Install Go 1.27.5 or newer and run these commands from a terminal.

```bash
git clone https://github.com/InkyQuill/color-mcp.git
cd color-mcp
go build -o color-mcp .
```

If you already have the source, run the build from the repository root. On
Windows, use `go build -o color-mcp.exe .`.

To install a tagged version with Go instead, run
`go install github.com/InkyQuill/color-mcp@latest`. Go installs the executable
in `GOBIN` when set, or in the `bin` directory under the first entry in
`go env GOPATH`.

## Connect an MCP client

Configure Color MCP as a local stdio server. The client starts the executable
as a child process. In clients that use an `mcpServers` JSON object, merge this
entry into the existing configuration.

```json
{
  "mcpServers": {
    "color-mcp": {
      "command": "/path/to/color-mcp"
    }
  }
}
```

Replace `/path/to/color-mcp` with the full path to the executable you built or
installed. On macOS or Linux, `pwd` in the checkout gives you the directory
for the source build. On Windows, include `.exe` and escape backslashes in
JSON, for example `C:\\tools\\color-mcp.exe`.

For Claude Desktop, edit `claude_desktop_config.json` in
`~/Library/Application Support/Claude/` on macOS or `%APPDATA%\Claude\` on
Windows, then fully quit and reopen the app. For clients with another config
format, use the same executable path as the stdio launch command. See the
[MCP client setup examples](https://py.sdk.modelcontextprotocol.io/get-started/real-host/).

## Convert your first color

In your client, ask “Use the Color MCP server to convert `rgb(255, 0, 0)` to
OKLCH.” If your client exposes direct tool calls, select `convert_color` with
the following arguments in the `tools/call` payload.

```json
{"name":"convert_color","arguments":{"color":"rgb(255, 0, 0)","target_format":"oklch"}}
```

The server returns this text. Your client may present it differently.

```text
Input color: rgb(255, 0, 0) (format: rgb)
Output color: oklch(0.6280 0.2577 29.23) (format: oklch)
Alpha preserved: true
```

If the client cannot find the tool, check that its configured command points
to the executable and reload its MCP configuration.

See the [tool reference](README.md#mcp-tools) for batch conversion, format
detection, comparison, and alpha handling.
