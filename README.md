# Scruple Wallet Connect (SWC) & Layer 1 Scraps

Draft specification for sovereign, non-custodial wallet connectivity and
chain-verifiable Nostr Scrap receipts on Scruple Layer 1.

**Status:** Draft v0.1 (2026-12) — not yet published; working draft.
**License:** [CC0-1.0](LICENSE) (public domain dedication).

## Contents

| Part | Topic |
|---|---|
| [Part I](SPEC-SWC-SCRAPS.md#part-i--l1-discovery--trustless-scrap-receipts) | **L1 Scraps** — address discovery via NIP-A3 (`kind:10133`) and trustless, chain-verifiable Nostr Scrap receipts (`kind:9323`, provisional) with client verification and `(txid, vout)` replay protection. |
| [Part II](SPEC-SWC-SCRAPS.md#part-ii--scruple-wallet-connect-swc-nip-47-extension) | **Scruple Wallet Connect (SWC)** — a NIP-47 extension (`scruple_l1`) for client ↔ wallet RPC over Nostr relays: `nip44_v2`-only transport, per-connection budgets, `idempotency_key` + `unsure` reconciliation contract, Scruple L1 error codes. |
| [Part III](SPEC-SWC-SCRAPS.md#part-iii--optional-windowscruple-browser-provider) | **`window.scruple`** — optional browser-extension provider mirroring the RPC schema 1:1. |

## Design in one paragraph

Scruple Layer 1 is UTXO-based and non-interactive: receiving needs only a static
`xsl1...` address; sending needs only UTXO reading, SQIsign Level 1 signing and
raw-transaction broadcast. SWC adds no receiver-side server, no custodial hub and
no view-key watcher: clients talk to the user's own wallet over encrypted Nostr
relay events (NIP-47 core kinds `13194`/`23194`/`23195`, `nip44_v2` mandatory),
and recipients' feeds learn about a Scrap from a public `kind:9323` receipt that
any client can verify directly against L1 (mempool or SPV Merkle proof). All
amounts are **grains** (`1 XSL = 100,000,000 grains`) encoded as base-10
unsigned integer strings.

## Repository layout

```
README.md               this file
SPEC-SWC-SCRAPS.md      the specification (Parts I–III)
CHANGELOG.md            draft history and deviations
LICENSE                 CC0-1.0
CONTRIBUTING.md         spec-change conventions
```

## Status & upstream targets

This repository is the authoritative working draft. Upstream submissions were
opened 2026-12-16 as three separate, scoped PRs:

- [`nostr-wallet-connect/nwc#16`](https://github.com/nostr-wallet-connect/nwc/pull/16)
  — the NIP-47 `scruple_l1` extension (methods, error codes,
  `idempotency_key`/`unsure` contract);
- [`nostr-protocol/nips#2584`](https://github.com/nostr-protocol/nips/pull/2584)
  — a minimal NIP-A3 PR adding `"scruple"` (`xsl1...`) as a payment target;
- [`nostr-protocol/nips#2585`](https://github.com/nostr-protocol/nips/pull/2585)
  — a separate draft NIP for the L1 Scrap Receipt (`kind:9323`, provisional
  pending kind confirmation) and its verification / anti-replay rules.

No protocol number has been assigned to SWC upstream. `kind:9323` is
provisional and may be renumbered before public release.

## Implementations

Reference implementations (not part of this repository) target:

- `@scruple/swc-core` (TypeScript, zero-DOM: URI/SSRF guard, `nip44_v2` framing,
  per-relay WebSocket pool, budget/idempotency store, receipt verifier,
  `SWCClient` / `SWCWalletService`);
- a browser MV3 SWC wallet (Electuary backend) exposing SWC over relays and
  `window.scruple`;
- client adapters (web Nostr clients; routing priority: paired SWC URI →
  `window.scruple` → static-QR fallback).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes are discussed here first; no
implementation code lives in this repository.
