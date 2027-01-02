# SWC test vectors

Language-neutral JSON conformance vectors for **SWC `scruple_l1`** (`SPEC-SWC-SCRAPS.md`) and **`scruple_ecash` v0.4.4** (`SPEC-SWC-ECASH.md`). Any implementation — Kotlin/Android, Rust, TypeScript,
Swift, Go — can consume these files directly to verify protocol behaviour.

| File | Covers |
|---|---|
| `uri-ssrf.json` | Relay URL SSRF guard (`wss://`-only; rejects loopback, private, link-local, CGNAT, NAT64-internal, cloud-metadata and non-canonical IPv4/IPv6 literals), `nostr+walletconnect://` URI parsing, `scruple:` and `payto://scruple/` payment links |
| `nip44-envelopes.json` | Fixed-key `nip44_v2` envelopes: valid request/response decrypt; `nip04` or untagged → `UNSUPPORTED_ENCRYPTION`; tampered signature / wrong sender → `UNAUTHORIZED`; wrong kind → `INTERNAL` |
| `budget-renewal.json` | `periodSeconds`, budget renewal rollovers (`daily` / `weekly` / `monthly` / `yearly` / `never`), `canAutoApprove` (`auto`, `quotaExceeded`) — uncapped auto-approve by default, opt-in `requireApproval`, `max_single`-only cap and total-cap quota rules (see below) |
| `scrap-receipts-9323.json` | NIP-A3 `payto` extraction, signed `kind:9323` receipts, pre-target / backdated / block-window / future rejection, contested `(txid, vout)` dedupe, follow-graph preference, invalid-signature drop |
| `ecash-methods.json` | `scruple_ecash` RPC param vectors, canonical Model A `kind_10022_tags` (always canonical when eCash enabled, client never auto-publishes), optional `sender_nostr_pubkey`, and backend outcome cases (`UNSUPPORTED_MINT`, `MINT_UNAVAILABLE`, non-throwing `wrong_key`, `already_claimed`, `unmatched_mint` zero-SSRF, strictly malformed `INVALID_TOKEN`) |
| `ecash-tip-context-hash.json` | NIP-E2 Appendix D `scruple-nostr-tip-v1` context-hash payload & BLAKE3 vectors (`e`/`a` length-prefixed layout), note-secret cases, and `kind_9322_tag_cases` asserting symmetric `e` and `a` tag + `context_hash` emission |
| `ecash-v042-canonical.json` | Canonical `scruple_ecash` wire vectors (v0.4.4 aligned; filename kept stable): 3-element `mint`/`u` tags, Model A `kind_10022_tags` rules, `a` stream tag binding example, non-throwing claim outcome matrix, and `window.scruple` `v0.4.x` L1-only vs `v0.5.0` opt-in transport scope |
| `nip78-backup-gzip.json` | §8 NIP-78 `kind:30078` `gzip-v1` wire vectors: constants (`BLAKE3` domain, NIP-44 v2 `<65535` B hard cap / `<60000` B target / `0x02` header), deterministic outer plaintext JSON + base64 gzip sample (100% synthetic fixtures), 4 monotonic anti-rollback cases, and event tag validation cases |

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
- Backup `masterSeedHex` `0xab` × 64 and `scashAvectorToken` / `scashAexampleToken` strings are non-decodable synthetic placeholders (checksum-invalid, never real tokens)

`uri-ssrf.json` and `budget-renewal.json` are fully deterministic. The event-based
files (`nip44-envelopes.json`, `scrap-receipts-9323.json`) embed fixed captured
events: `nip44_v2` encrypts with a fresh nonce, so an independent regeneration
produces new (equally valid) ciphertexts, event ids and signatures. Treat the
committed events as immutable vectors; validate by running the expected outcomes
in the `expect` objects.

## License

CC0-1.0 — dedicated to the public domain (see [`../LICENSE`](../LICENSE)).
