# SWC test vectors

Language-neutral JSON conformance vectors for **`swc-spec` v0.1.0**
(`SPEC-SWC-SCRAPS.md`). Any implementation — Kotlin/Android, Rust, TypeScript,
Swift, Go — can consume these files directly to verify protocol behaviour.

| File | Covers |
|---|---|
| `uri-ssrf.json` | Relay URL SSRF guard (`wss://`-only; rejects loopback, private, link-local, CGNAT, NAT64-internal, cloud-metadata and non-canonical IPv4/IPv6 literals), `nostr+walletconnect://` URI parsing, `scruple:` and `payto://scruple/` payment links |
| `nip44-envelopes.json` | Fixed-key `nip44_v2` envelopes: valid request/response decrypt; `nip04` or untagged → `UNSUPPORTED_ENCRYPTION`; tampered signature / wrong sender → `UNAUTHORIZED`; wrong kind → `INTERNAL` |
| `budget-renewal.json` | `periodSeconds`, budget renewal rollovers (`daily` / `weekly` / `monthly` / `yearly` / `never`), `canAutoApprove` (`auto`, `quotaExceeded`) — uncapped auto-approve by default, opt-in `requireApproval`, `max_single`-only cap and total-cap quota rules (see below) |
| `scrap-receipts-9323.json` | NIP-A3 `payto` extraction, signed `kind:9323` receipts, pre-target / backdated / block-window / future rejection, contested `(txid, vout)` dedupe, follow-graph preference, invalid-signature drop |

## Budget vs. approval semantics (`canAutoApprove`)

The approval mode is separate from the spending cap:

- **No cap and `requireApproval` unset/false → `auto: true`** — 1-click dust-NWC default (no popup).
- **`requireApproval: true`** → `auto: false` (manual approval on every payment); caps still enforced.
- **`totalBudgetGrains` set** → auto within the cap; exceeding the total → `quotaExceeded: true`
  (`QUOTA_EXCEEDED`); exceeding `maxSinglePaymentGrains` → `auto: false` (interactive escalation).
- **Only `maxSinglePaymentGrains` set (no total)** → auto up to the single cap, interactive above it.

## Fixed fixtures

- Client secret: `0x11` × 32 · Wallet secret: `0x22` × 32 · Other secret: `0x33` × 32
- `created_at` anchored at `nowSec = 1797400000`
- Mainnet address: Bech32m v1 hash `0xab` × 32

`uri-ssrf.json` and `budget-renewal.json` are fully deterministic. The event-based
files (`nip44-envelopes.json`, `scrap-receipts-9323.json`) embed fixed captured
events: `nip44_v2` encrypts with a fresh nonce, so an independent regeneration
produces new (equally valid) ciphertexts, event ids and signatures. Treat the
committed events as immutable vectors; validate by running the expected outcomes
in the `expect` objects.

## License

CC0-1.0 — dedicated to the public domain (see [`../LICENSE`](../LICENSE)).
