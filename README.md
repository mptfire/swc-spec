<p align="center">
  <img src="assets/swc-hero-banner.png" alt="Scruple Wallet Connect — Sovereign 1-Click L1 Scraps on Nostr" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/mptfire/swc-spec/releases/tag/v0.1.0"><img src="https://img.shields.io/badge/spec-v0.1.0-8B5CF6?style=flat-square" alt="Spec v0.1.0" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-10B981?style=flat-square" alt="CC0-1.0 License" /></a>
</p>

# Scruple Wallet Connect (SWC) & Layer 1 Scraps

**Sovereign, 1-click Layer 1 Scruple (`XSL`) tipping on Nostr** — built as an optional NIP-47 (`scruple_l1`) extension with NIP-A3 address discovery and trustless, chain-verifiable `kind:9323` receipts.

Because Scruple Layer 1 is UTXO-based and post-quantum (SQIsign Level 1), receiving requires only a static `xsl1...` address and sending requires **zero Lightning hubs, zero LNURL servers, and zero view-key watchers**.

---

## How It Works

<p align="center">
  <img src="assets/swc-architecture.png" alt="Zero Servers. Pure Layer 1: NIP-A3 Discovery, SWC Relay RPC, SPV Receipt" width="100%" />
</p>

| Layer | Nostr Kind / Mechanism | Role |
|---|---|---|
| **Address Discovery** | **NIP-A3 (`kind:10133`)** | Recipient publishes `["payto", "scruple", "xsl1..."]` without `kind:0` profile-editor clobbering. |
| **Capability Discovery** | **NIP-47 (`kind:13194`)** | Wallet advertises `scruple_l1` + `nip44_v2` so multi-rail NWC clients never cross-fire Scruple L1 and Lightning (`pay_invoice`). |
| **Wallet RPC** | **NIP-47 (`kind:23194` / `23195`)** | Encrypted `nip44_v2` RPC (`get_info`, `get_balance`, `get_budget`, `pay_scruple`, `lookup_payment`, `make_scruple_address`) over `nostr+walletconnect://` or `window.scruple`. |
| **On-Chain Receipt** | **Draft NIP (`kind:9323`)** | Public, chain-verifiable L1 Scrap receipt verified via SPV dual-root Merkle proofs or Electuary compact block filters. Orthogonal to L2 eCash (`kind:9322` / `10022`). |

All monetary values use **`grains`** (`1 XSL = 100,000,000 grains`, dust relay floor `5,000` grains), serialized as base-10 unsigned integer strings to avoid IEEE-754 precision loss.

---

## Security & Privacy Model

<p align="center">
  <img src="assets/swc-security-guarantees.png" alt="Audited Protocol Guarantees: Rail-Safe NWC, Strict nip44_v2, Safe UTXO Spend, Anti-Replay Receipts" width="100%" />
</p>

* **Strict `nip44_v2` & Anti-Oracle:** `nip04` and untagged events are rejected (`UNSUPPORTED_ENCRYPTION`); signatures are verified before decryption; unknown or revoked client pubkeys receive zero replies.
* **SSRF-Guarded Independent Relays:** `nostr+walletconnect://` URIs enforce `wss://` only and block loopback, private, link-local, CGNAT, NAT64-internal, cloud-metadata, and non-canonical IPv4/IPv6 targets. Relays operate independently so one stalled relay cannot block healthy ones.
* **Safe UTXO Broadcast (`idempotency_key` + `"unsure"`):** Wallets persist an `"unsure"` record *before* network submission so mid-flight drops reconcile via `lookup_payment` instead of blind-retry double-spends. Outgoing `pay_scruple` requests carry `["expiration", "<unix-ts>"]` to block stale replay across budget rollovers.
* **Anti-Replay & Backdating Protection (§1.3):** Clients deduplicate `kind:9323` receipts globally by `(txid, vout)`, reject receipts predating the target event or mined block window (`block_time - 3600`), prefer follow-graph signers, and flag conflicting claims as **contested**.
* **Passive-Reader Privacy:** Receipt verification is lazy/batched for visible badges rather than firing unbatched third-party lookups on scroll.

---

## Specification & Artifacts

* **Full Specification (`scruple_l1` + Part III browser provider):** [`SPEC-SWC-SCRAPS.md`](SPEC-SWC-SCRAPS.md)
* **eCash Extension Spec (`scruple_ecash` RPCs, §6.3 NIP-78 backup, `v0.5.0` optional provider contract):** [`SPEC-SWC-ECASH.md`](SPEC-SWC-ECASH.md) (canonical for `v0.4.4`)
* **Release `v0.1.0` (Markdown + PDF + `SHA256SUMS.txt`):** https://github.com/mptfire/swc-spec/releases/tag/v0.1.0
* **Test Vectors:** [`test-vectors/`](test-vectors/) — language-neutral JSON conformance fixtures (URI/SSRF, `nip44_v2` envelopes, grain budget rollovers, `kind:9323` receipts, `scruple_ecash` methods/outcomes, §6.3 NIP-78 backup)
* **Nostr / GRASP Mirror (`ngit`):** `nostr://npub1zsyt45zfh2u28zuhvp66lljp8s6jrwlw7ckvfn34255e7jt37t9qx0xwsm/relay.ngit.dev/swc-spec`

### Reference Implementations

* **Reference Web Nostr Client (dual-rail SWC + NIP-E2 tips):** [Fire Wisp Web](https://firewisp.de) — live `kind:10022` settings and `kind:9322` tipping against conformant SWC wallets.

### Upstream Trackers

* **`scruple_l1` is maintained here as an independent CC0-1.0 extension spec.** The
  [`nostr-wallet-connect/nwc`](https://github.com/nostr-wallet-connect/nwc) registry is
  Bitcoin/Lightning-only — its maintainers closed both the draft PR
  [`#16`](https://github.com/nostr-wallet-connect/nwc/pull/16) and the follow-up proposal
  issue [`#17`](https://github.com/nostr-wallet-connect/nwc/issues/17) ("bitcoin only,
  sorry"). Wallets and clients that want Scruple L1 can still adopt this spec under the
  `kind:13194` `extensions` namespace (`scruple_l1`).
* [`nostr-protocol/nips#2584`](https://github.com/nostr-protocol/nips/pull/2584) — NIP-A3 `"scruple"` `payto` type
* [`nostr-protocol/nips#2585`](https://github.com/nostr-protocol/nips/pull/2585) — `kind:9323` Layer 1 Scrap Receipts draft
* [`nostr-protocol/nips#2579`](https://github.com/nostr-protocol/nips/pull/2579) — **NIP-E2: Scruple Tips** (`kind:10022` / `kind:9322`, SIP-0002 eCash tips; official number assigned 2026-12-30)

---

## License

Dedicated to the public domain under [**CC0-1.0**](LICENSE). Implement freely in any wallet, relay, or Nostr client.
