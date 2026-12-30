# Changelog

All notable changes to the SWC & L1 Scraps specification are recorded here.
The format follows a simplified Keep-a-Changelog convention; this is a
specification, not software, so entries describe normative text changes.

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
