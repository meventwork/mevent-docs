# Security and trust model

Mevent is in development. Consistency is not authenticity.

## What is established by each operation?

- Reconciliation identifies discrepancies against supplied data. It cannot establish that a reference includes all canonical events.
- RPC comparison can detect differences between sources, not shared omissions, provider collusion, or canonical finality.
- Receipt root comparison checks supplied ordered receipt bytes against a supplied root. The header must be authenticated independently before this becomes a blockchain trust assertion.
- An Ed25519 signature identifies the signing key, not the truth of the signed event or the delivery status.

## Operational precautions

Keep API and MCP local until access control, abuse limits, logging policy and deployment hardening are implemented. Never commit RPC keys, private keys, tokens, or customer data. Do not send sensitive payloads to an untrusted service. Treat input sizes and block ranges as bounded. A failed network or verification operation must not be treated as a successful empty result.

## Vulnerability reports

For sensitive findings, coordinate a private reporting channel with the maintainers before publishing exploit details. No security audit or production assurance is claimed. General non-sensitive defects may be reported via the relevant repository's Issues page.
