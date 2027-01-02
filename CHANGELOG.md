# Changelog

All notable changes to the SWC & L1 Scraps specification are recorded here.
The format follows a simplified Keep-a-Changelog convention; this is a
specification, not software, so entries describe normative text changes.

## [0.4.4] — 2027-01-01 (`scruple_ecash` v0.4.4 alignment + vendor-neutral & privacy audit)

- **Model A — client-authoritative `kind:10022` (§2.1, §4.1):** wallets with eCash enabled
  always return canonical `kind_10022_tags` (no wallet-side empty-`[]` gating). Nostr clients
  MUST NEVER auto-publish `kind:10022` and MUST query live relay `kind:10022` for cross-wallet
  lock-key mismatch before any explicit user-initiated publish.
- **Symmetric `e`/`a` Appendix D context-hash binding (§4.1, §4.2):** `pay_ecash_tip` binds
  `target_event_id` and `target_a_tag` into `computeTipContextHash` and emits canonical
  `["e", …]`, `["a", …]`, `["k", String(kind)]` and 3-element `["u", …]` tags;
  `claim_ecash_tip` accepts/validates `target_a_tag` symmetrically.
  Added `kind_9322_tag_cases` vectors to `ecash-tip-context-hash.json`.
- **Non-throwing `already_claimed` claim outcome (§5.1, §7):** mint `"already spent"` /
  `TOKEN_ALREADY_SPENT` on `claim_ecash_tip` now resolves cleanly as
  `{ status: "already_claimed", claim_status: "already_claimed" }` alongside non-throwing
  `wrong_key`. `INVALID_TOKEN` stays strictly for malformed tokens; `MINT_UNAVAILABLE` for
  network/mint outages. *Old → new compatibility:* clients previously catching thrown
  `TOKEN_ALREADY_SPENT` errors must now handle result `status: "already_claimed"` (both mean
  non-retryable already spent); `TOKEN_ALREADY_SPENT` stays registered in the error-code enum
  for transport compatibility. No new RPC methods or event kinds added (5 methods unchanged).
- **Offline `TokenV1` public-alert validation (§4.3):** normative fail-closed offline rules
  (BLAKE3 checksum, suite `0x01`, minimal LEB128 `< 2^62`, exact `amount` tag, host `kind:10022`
  lock-key and `mint` allowlist match, bounded pending buffering before config load, and
  `blake3(scash)` replay deduplication in addition to `event.id`).
- **URL/SSRF, slot single-runtime & restore counter safety (§1.3, §8.4):** explicit scheme/SSRF
  hygiene, SIP-0003 one-live-runtime-per-slot note, monotonic `lastRevision = max(prev, applied)`
  on manual `>=` re-apply restores, slot-bound auto-backup timers, and post-restore counter-sync
  reconciliation (`needsCounterSync` spend guard when offline) plus untrusted backup size/KDF bounds.
- **Vendor-neutral & security scrub:** normative prose and examples use vendor-neutral
  wallet/client terminology (only wire-protocol string literals such as `app: "scrapper-ecash-backup"`
  and `d="scruple-ecash-backup:<slot>"` remain byte-exact). Reference client link isolated to a
  `Reference Implementations` note. Vectors audited to contain only synthetic placeholders
  (no checksum-valid `scashA` tokens, no real seeds or keys). App-specific local file backup
  format intentionally excluded from this wire spec.

## [0.4.2-draft] — 2027-01-01 (Part IV `scruple_ecash` canonical v0.4.2 + §6.3 NIP-78 + `v0.5.0` provider addendum)

- **New [`SPEC-SWC-ECASH.md`](SPEC-SWC-ECASH.md):** canonical home for the five
  `scruple_ecash` RPCs (`get_ecash_info`, `get_ecash_balance`, `pay_ecash_tip`,
  `claim_ecash_tip`, `lookup_ecash_payment`) with exact implemented TypeScript shapes
  (`EcashInfoResult.mints` `gateway_urls`, `EcashTipResult`, `EcashClaimResult`, `EcashLookupResult`).
- **Canonical tags:** 3-element `kind_10022_tags` (`pubkey` 166-hex, `mint` `[fedId, httpsUrl]`,
  `relay` `wssUrl`, no `d`/`scruple_pubkey`, `content: ""`, Send-Only `[]`); `kind_9322_tags`
  complete-verbatim rule (no duplicate `p`/`e`, no `P`, 3-element `u`). Optional
  `sender_nostr_pubkey` on Relay SWC (defaults to NIP-47 wallet pubkey).
- **Claim outcomes & errors:** non-retryable `wrong_key` result (`claim_status: "wrong_key"`,
  `WRONG_RECEIVER_KEY` code registered), `unmatched_mint` zero-SSRF, `UNSUPPORTED_MINT`
  vs `MINT_UNAVAILABLE` vs strictly-malformed `INVALID_TOKEN`.
- **§6.3 NIP-78 wire contract:** `kind:30078` `d="scruple-ecash-backup:<slot>"`, pseudonymous
  BLAKE3 vault key (`"scruple-ecash-backup-nostr-v1"`), NIP-44 v2 `< 65,535` B standard cap
  (`< 60,000` target, `0x02` header only), `enc: "gzip-v1"` envelope + pool-cache strip
  (`hot_pool_addrs`/`cold_vault_addrs` only on relay copy), monotonic `revision` anti-rollback,
  bare legacy `d` never parsed as bundle.
- **Part III transport scope:** `v0.4.x` `window.scruple` / `window.swc` explicitly L1-only;
  in-page eCash methods deferred to `v0.5.0+` with 5 mandatory security guardrails appended verbatim.
- **Test vectors:** mirrored `ecash-methods.json` + `ecash-tip-context-hash.json` and added
  canonical `v0.4.2` outcome/`kind_10022`/`window.scruple` and NIP-78 `gzip-v1` vectors.

## [0.2.0-draft] — 2026-12-31 (Part III v0.2 — browser provider API)

- **Part III rewritten (v0.2):** event-based multi-provider discovery
  (`swc:requestProvider` / `swc:announceProvider`, EIP-6963-style) is now the
  primary discovery mechanism; `window.swc` is the dedicated fallback; the
  `window.scruple` singleton is demoted to a non-clobbering legacy shim
  (`typeof === "undefined"` guard, `try/catch`, `configurable: true`).
- **Reserved non-SWC dApp names:** `connect`, `disconnect`, `getAddress`,
  `getPublicKey`, `getNetwork`, `getNodeInfo`, `signMessage`, `signTransaction`,
  generic verbs (`send`, `pay`, `getBalance`, `request`, `enable`) and global
  push events (`accountsChanged`, `networkChanged`, `chainChanged`) are OUT OF
  SCOPE for `SwcWindowProvider`; future SWC events use the `swc:` prefix and are
  origin-scoped (approved connections only).
- **Client rules:** mandatory capability check (`isSwcProvider`), rail gating on
  `getInfo().extensions` (`scruple_l1` / `scruple_ecash`), chooser on multiple
  providers, dynamic per-site (Option B) activation first-class.
- **README:** references **NIP-E2: Scruple Tips** (`kind:10022`/`kind:9322`,
  nostr-protocol/nips#2579, official number assigned 2026-12-30).

## [0.1.0-draft] — 2026-12-15 (Phase 1 review fixes, working draft)

Senior-dev review fixes applied before public release. All entries are
wire-schema-affecting or clarifying; none changes a method name or kind except
as noted.

- **§1.3 rule 4 — replay-guard hardening (security):** replaced the single
  "earliest valid event" tie-breaker with a four-part rule:
  pre-target rejection (`receipt.created_at < target_event.created_at` when an
  `e`/`a` tag is present), block-timestamp plausibility window
  (`created_at < block_time - 3600` rejected), earliest-valid wins, and an
  explicit "best-effort tie-breaker only" note (prefer follow-graph signers;
  mark conflicting receipts for the same `(txid, vout)` as **contested**).
  Closes a `created_at` backdating hijack where a forged receipt could steal
  attribution for a real on-chain spend.
- **Examples scrubbed of personal/client-specific strings:** the `alias`
  example, `make_scruple_address` label example, diagram client label, Part III
  routing heading and fallback name were genericized ("Example Scruple
  Wallet", "example-label", "Nostr web clients", "Static-QR fallback") so the
  specification carries no personal or product-specific strings.
- **§2.4 `pay_scruple` / `lookup_payment` status enums aligned
  (wire-schema change):** `pay_scruple` result `status` values are now
  `"mempool"` or `"unsure"` — the `"broadcast"` value is removed (it never
  existed in the `lookup_payment` status enum). Added the explicit transition
  map (`pending_approval` → `unsure` | `mempool` | `failed`; `unsure` →
  `mempool` | `confirmed` | `failed`; `mempool` → `confirmed` | `failed`) and
  the rule that `"unsure"` is returned only if signing completed and submission
  was attempted (never for pre-sign validation errors). *Impact: any
  implementation written against draft v0.1 before this change must accept
  `"mempool"` in `pay_scruple` results.*
- **§2.5 error codes table cleaned up and corrected:**
  - added an **Origin** column (`NIP-47` core vs `SWC`); NIP-47's core list
    defines `OTHER`, which was missing and is now included; `USER_REJECTED`,
    `INVALID_ADDRESS`, `DUST_AMOUNT`, `FEE_EXCEEDED`, `UTXO_LOCKED`,
    `WALLET_LOCKED` are SWC codes; `UNSUPPORTED_ENCRYPTION` can also be
    triggered by an omitted `encryption` tag (per NIP-47);
  - **Safe to Retry?** column is now strictly `Yes` / `No` / `Conditional`;
    retry conditions moved into the **Meaning / Client Action** column;
  - added: any retry of `pay_scruple` MUST reuse the same `idempotency_key`.
- **§2.2 / §2.4 `get_info` schema clarifications:** `methods` and `extensions`
  are unordered sets (clients MUST NOT depend on order); stated that `08`,
  `09`, `13` reference the numbered optional extension specs in
  `nostr-wallet-connect/nwc` (NWC-08, NWC-09, NWC-13) and are **not** NIP
  numbers.
- **§2.4 `make_scruple_address` schema:** params stated as `{}` or
  `{ "label"?: string }` with `label` explicitly optional (matches Part III
  `WindowScruple`).
- **§1.3 confirmed-badge wording + source citation:** added the
  `scruple-electrum` `PROTOCOL.md` verification formula
  `header.merkle_root = BLAKE3("scruple-block-root-v1" || tx_root || wt_root)`;
  `wt_root` is confirmed correct (verified against
  `scruple-money/scruple-electrum` @ `00a216c`, `PROTOCOL.md` L109–138 and
  `src/protocol.rs` `get_merkle` handler).
- **Phase 1 kind/tag scan (no text change required):** `kind:9323` and
  `kind:9322`/`kind:10022` are absent from live `nostr-protocol/nips`
  (`adf7c72`) and from `nostr-protocol/registry-of-kinds` (`07f597a`);
  PR #2579 ("NIP-XX: Scruple Tips") claims `kind:10022` + `kind:9322` for
  Scruple eCash, consistent with this spec's "orthogonal L2" wording;
  `kind:10133` matches NIP-A3 (`["payto", "<type>", "<address>"]`); NIP-47
  confirms `13194`/`23194`/`23195`, the `encryption` tag (`nip44_v2`), and
  that extensions live in `nostr-wallet-connect/nwc`. Full scan results and
  URLs are recorded in the Phase 1 review packet (not part of this repository).

## [0.1.0-draft] — 2026-12-15 (working draft, Phase 0 import)

- Imported the draft specification `SPEC-SWC-SCRAPS.md` as supplied
  (Parts I–III), verbatim.
- Repository housekeeping: `README.md`, `LICENSE` (CC0-1.0),
  `CONTRIBUTING.md`, `.gitignore`.
