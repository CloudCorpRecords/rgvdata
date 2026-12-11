# rgvdata

Rio Grande Valley market data: free series, samples and a paid-endpoint catalogue, rebuilt. rgvdata is a local forwarding client for the hosted MCP service at fronterasignal.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_endpoints`** — List every paid Frontera Signal endpoint before you spend anything.
- **`get_sample`** — Get a real answer from one paid endpoint for free, exactly as a paid call returns it, so you can check the fields, dates and coverage before you pay. Required: `endpoint`.
- **`how_to_pay`** — Get the exact URL to call for a paid answer, with its price, network and asset. Required: `endpoint`.
- **`get_free_series`** — Get the latest 4 weeks of a weekly Rio Grande Valley series for free: permits-weekly (building permits by city), cost-basket-weekly (building-input prices), absorption (housing supply), labor-ranges (labor and financing conditions) or calls (graded forecasts). Required: `series`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/rgvdata mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "rgvdata": {
      "command": "npx",
      "args": ["-y", "@reneturcios/rgvdata", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/rgvdata
docker run --rm ghcr.io/cloudcorprecords/rgvdata list_endpoints '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
rgvdata list_endpoints '{}'
rgvdata get_sample '{"endpoint":"snapshot"}'
rgvdata --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `RGVDATA_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://fronterasignal.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so rgvdata sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `rgvdata error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
