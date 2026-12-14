# Developer quickstart

Prerequisites: Git, Node.js 22 or newer, stable Rust. No wallet, funds or RPC key are required for local tests.

## Run the API

```sh
git clone https://github.com/meventwork/mevent-api.git
cd mevent-api
npm test
npm start
```

In another terminal:

```sh
curl http://127.0.0.1:8787/health
curl -X POST http://127.0.0.1:8787/v1/reconcile \
  -H 'Content-Type: application/json' \
  -d '{"reference":[{"id":"evt-1","payload":"transfer"},{"id":"evt-2","payload":"swap"}],"observed":[{"id":"evt-1","payload":"transfer"}]}'
```

The second call should report evt-2 as missing, with authenticated=false and consistent=false. The API is local-only and not a production service.

## Run the Core and Studio

```sh
git clone https://github.com/meventwork/mevent-core.git
cd mevent-core
cargo test
```

In a separate directory:

```sh
git clone https://github.com/meventwork/mevent.git
cd mevent
npm install
npm test
npm run dev
```

The Studio is independent of the local API and uses simulated events.

## SDK, CLI and MCP

- [SDK](https://github.com/meventwork/mevent-sdk): import MeventClient from src/client.mjs.
- [CLI](https://github.com/meventwork/mevent-cli): run node src/cli.mjs reconcile fixtures/gap.json. Exit 2 indicates discrepancy.
- [MCP](https://github.com/meventwork/mevent-mcp): configure the host to run node /absolute/path/to/mevent-mcp/src/main.mjs over stdio; the API must be running.

## Cross-repository integration

See [Mevent Examples](https://github.com/meventwork/mevent-examples) for reproducible pinned integration tests and an executable two-RPC discrepancy audit. The tests use local or mocked data and need no chain credentials. For actual RPC calls, supply an independently verified network ID and endpoints yourself. Read the [security model](security.md) first.
