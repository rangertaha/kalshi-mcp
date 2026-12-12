# kalshi-mcp

[![CI](https://github.com/rangertaha/kalshi-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/rangertaha/kalshi-mcp/actions/workflows/ci.yml)

An [MCP](https://modelcontextprotocol.io) server written in Go for the [Kalshi](https://kalshi.com) prediction markets API.
It runs over stdio so Claude Desktop, Claude Code, Cursor and other MCP clients can call it.

This is an early version with one read-only toolset. Tool names and config may still change.

* Market data tools work without an API key
* With a key, requests are signed with Kalshi's RSA-PSS scheme
* `KALSHI_TOOLSETS` turns toolsets on or off and `KALSHI_READONLY` hides any tool that writes

## Requirements

* [Go](https://go.dev/doc/install) to build from source
* A Kalshi API key (optional, only for authenticated endpoints)

## Installation

```sh
go install github.com/rangertaha/kalshi-mcp/cmd/kalshi@latest
```

Or build from source, the binary ends up in `./bin/kalshi`

```sh
git clone https://github.com/rangertaha/kalshi-mcp
cd kalshi-mcp
make build
```

## Configuration

Everything is read from the environment. For local development, copy `.env.example`
to `.env` and the server loads it on startup. Variables already set in the shell win.

| Variable             | Required | Description |
| -------------------- | :------: | ----------- |
| `KALSHI_API_KEY_ID`  | no | Access key ID. Set it with `KALSHI_PRIVATE_KEY`, or leave both empty |
| `KALSHI_PRIVATE_KEY` | no | PEM RSA private key used to sign requests |
| `KALSHI_BASE_URL`    | no | API base URL (default `https://api.elections.kalshi.com/trade-api/v2`) |
| `KALSHI_TOOLSETS`    | no | Comma-separated toolsets to enable, or `all` (default) |
| `KALSHI_READONLY`    | no | `true` to expose only read-only tools |

## Usage

Check that the API is reachable

```sh
kalshi test
```

Run the MCP server over stdio (this is also what a bare `kalshi` does)

```sh
kalshi mcp
```

Add it to Claude Code

```sh
claude mcp add kalshi -- kalshi mcp
```

The repo also has a `.mcp.json` that runs the server with `go run`, so Claude Code
picks it up when opened in a checkout.

## Tools

| Toolset   | Tools |
| --------- | ----- |
| `markets` | `markets_list` (filter by status or event ticker), `markets_get` (one market by ticker) |

Prices are in cents (0-100), which is the implied probability.

There is one prompt, `market_odds`, which loads a market and explains what its prices mean.

## TODO

* `events` toolset: list and get events with their markets
* `portfolio` toolset: balance and positions (needs auth)
* `orders` toolset: list, create and cancel orders (needs auth)

## License

[MIT](LICENSE)
