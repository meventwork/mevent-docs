# Architecture

Mevent separates event acquisition, consistency checking, cryptographic verification, and delivery. These are different trust boundaries.

```mermaid
flowchart LR
  A[EVM RPC A] --> I[Indexer]
  B[EVM RPC B] --> I
  I --> E[RPC audit example]
  E --> S[SDK]
  S --> P[Local API]
  C[CLI] --> P
  M[MCP] --> P
  R[Rust Core] -. planned bridge .-> P
  V[Receipt root verifier] -. planned integration .-> R
  N[Signed attestations] -. planned delivery integration .-> R
  W[Studio] -. independent fixture .-> P
```

Solid edges describe implemented local interfaces or example code. Dotted edges are not integrated.

## Modules

| Component | Implemented scope | Trust boundary |
| --- | --- | --- |
| Core | Reconciliation, anchored block continuity | Caller supplies block hashes and reference |
| Indexer | Bounded EVM RPC log adapter | RPC results are unauthenticated |
| API | Local JSON reconciliation | Caller-supplied reference, separate from Rust |
| SDK / CLI / MCP | Local API clients | No production endpoint |
| Verifier | Receipt trie root comparison | Does not authenticate the block header |
| Node | Ed25519 attestation primitives | Not proof of event delivery |
| Contracts | Noncustodial commitment registry prototype | Not deployed |
| Studio | Interactive fixture tools | Simulation, not live chain |
| Examples | Local integration and RPC discrepancy audit | Mocked RPC tests, no deployed service |
| Infra | Local container configuration | Loopback-only |

## Event identity

Use chain ID, block hash, transaction hash and log index. Block hash is part of identity to distinguish reorganizations. Preserve payload and detect conflicting data even when identity matches. Never silently deduplicate reference errors.

## Production gaps

The Rust-to-API bridge, canonical finalized header acquisition, receipt authentication and chain-specific encoding, persistent indexing and replay, and operator trust model remain incomplete. See [security model](security.md) and [quickstart](quickstart.md). CI results are available in each repository's Actions tab.
