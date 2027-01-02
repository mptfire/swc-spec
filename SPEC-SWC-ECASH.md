# SWC Extension Specification — `scruple_ecash` (Federated eCash & NIP-E2 Tips)

Status: **Canonical for `v0.4.4`** · CC0-1.0 · Companion extension to [`SPEC-SWC-SCRAPS.md`](SPEC-SWC-SCRAPS.md)
Reference wire protocols: **NIP-E2: Scruple Tips** (`nostr-protocol/nips` PR `#2579`, `kind:10022` / `kind:9322`), SIP-0002 (`@scruple/sdk`), SIP-0003 (device codes), NIP-78 (`kind:30078`).
Normative keywords (`MUST`, `MUST NOT`, `SHOULD`, `MAY`) follow RFC 2119.

---

## 1. Capability Discovery & Transport Baseline

`"scruple_ecash"` extends `"scruple_l1"` and is advertised in NIP-47 `get_info` / `kind:13194` (`extensions` tag) **only** when the wallet's eCash module is user-enabled (`ecashEnabled`, default **`false`**) and unlocked. Without eCash enabled, all five methods below return `NOT_IMPLEMENTED` and never load eCash WASM or spawn eCash workers.

The five relay SWC method names are:

- `get_ecash_info`
- `get_ecash_balance`
- `pay_ecash_tip`
- `claim_ecash_tip`
- `lookup_ecash_payment`

### 1.1 Transport Scope (`v0.4.x` vs. `v0.5.0+`)

- **In `v0.4.x` (including `v0.4.4`):** `window.scruple` and `window.swc` browser providers are **Layer 1 only** (`getInfo`, `getBalance`, `getBudget`, `payScruple`, `lookupPayment`, `makeScrupleAddress`). All `scruple_ecash` operations run **exclusively over Relay SWC** (`nostr+walletconnect://`, NIP-47 `kind:23194` request → `kind:23195` response, `nip44_v2` only). Web clients MUST NOT send eCash calls to `window.scruple`/`window.swc` in `v0.4.x`, and MUST NOT treat a relay `kind:13194` advertising `scruple_ecash` as implying `window.scruple` exposes eCash methods.
- **In `v0.5.0+`:** in-page `window.scruple` eCash methods are **optional** for providers and governed by the [Optional Browser Provider (`window.scruple`) eCash Extension](#optional-browser-provider-windowscruple-ecash-extension) appended below.

### 1.2 General Wire Rules

- **Amounts:** unsigned base-10 integer strings in **grains** (`1 XSL = 100,000,000 grains`), never IEEE-754 floats.
- **Encryption:** NIP-44 v2 (`nip44_v2`) only on Relay SWC (`["encryption", "nip44_v2"]`); `nip04` or untagged envelopes are rejected (`UNSUPPORTED_ENCRYPTION`).
- **Limits & finality:** tip note amounts satisfy `1 <= note_grains < 2^62` and `amount_grains` MUST strictly exceed the federation's `swap_fee_grains`. `TokenV1` carries 1–4 notes. eCash swaps settle at the federation (no L1 mempool window); `pay_ecash_tip` MUST lock notes P2PK to `recipient_scruple_pubkey` (never emit an unlocked bearer code for a NIP-E2 `pay_ecash_tip`).

### 1.3 URL, SSRF, Key & Slot Runtime Hygiene

- **Strict schemes & SSRF:** federation gateway URLs MUST use `https://` and relay URLs MUST use `wss://` (non-production local loopback `http://` is permitted **only** in an explicit devnet build and never in production mainnet builds). Loopback, RFC-1918 private, link-local, CGNAT (`100.64.0.0/10`), NAT64-internal, cloud-metadata (`169.254.169.254`), and non-canonical IPv4/IPv6 literals MUST be rejected per `test-vectors/uri-ssrf.json`.
- **Zero-SSRF for unjoined mints:** wallets and clients MUST NOT fetch a token's embedded `gateway_url` or an event's `u` tag URL unless that federation is already explicitly joined locally. Unjoined federations return `unmatched_mint` with **zero** outbound HTTP requests.
- **Secret hygiene:** NIP-44 **v2** (`nip44_v2`) is the only permitted Relay SWC payload encryption (`nip04` rejected). Nostr private keys (`nsec`), pairing `secret=` values, and seed phrases MUST never be published to relays or placed in cleartext URLs.
- **SIP-0003 slot single-live-runtime rule:** each slot (`Slot 0` root seed, `Slot N` `sub_seed_N` device code) has its **own independent** L1 keys, SQIsign lock key, and eCash blinding-note counters. **At most ONE live eCash runtime per slot MAY run at any moment.** Different slots (`Slot 0` and `Slot 1`) are independent wallets and MAY run concurrently on different devices via their separate slot codes. Wallet UIs MUST warn against and block flows that start a second live runtime on the *same* slot concurrently, preventing blinding counter reuse and nullifier double-spend races.

---

## 2. `get_ecash_info`

**Params:** `{}`

**Result (`EcashInfoResult`):**

```ts
export interface EcashInfoResult {
  scruple_pubkey: string;        // 166-hex lowercase SQIsign receive pubkey
  prev_pubkeys: string[];        // retired 166-hex pubkeys still claimable (may be [])
  mints: Array<{
    federation_id: string;       // 64-hex lowercase
    network?: string;            // e.g. "mainnet" | "devnet"
    gateway_urls: string[];      // joined guardian https URLs for this wallet (preferred/canonical first when known)
  }>;
  total_spendable_grains: string;
  kind_10022_tags: string[][];   // canonical SIP-0002 kind:10022 tags — always returned when eCash enabled (Model A)
}
```

### 2.1 Canonical `kind_10022_tags` — Model A (Client-Authoritative `kind:10022`)

Wallets with eCash enabled (`ecashEnabled === true`) **MUST always return canonical `kind_10022_tags`** from `get_ecash_info` regardless of any wallet-side receiving or designated-receiver toggle. Wallets **MUST NOT** return `[]` based on a wallet-local Send-Only setting (there is no wallet-side permission switch gating the receive-key template).

Canonical tag array (`content: ""` on the resulting `kind:10022` event):

1. `["pubkey", "<166-hex scruple_pubkey lowercase>"]` — exactly one, first tag.
2. Zero or more `["pubkey_prev", "<166-hex lowercase>"]` — deduplicated, never equal to active `pubkey`.
3. One or more 3-element `["mint", "<64-hex federation_id lowercase>", "<canonical https:// URL>"]` — deduplicated per `federation_id`. For Grownostr (`federation_id = 927995125a1100a2e1ee6d56d048632008d18a52911047bec85b2f7ffbf0f9f5`) canonical URL is **`https://scruple.grownostr.org`** (never 2-element `["mint", url]`, never an arbitrary non-canonical guardian mirror host when canonical exists).
4. Zero or more `["relay", "<wss:// URL>"]` — valid public `wss://` relay URLs (deduplicated, trailing slash stripped).

`kind_10022_tags` MUST NOT contain `d`, `scruple_pubkey`, or any non-standard tag keys.

**Client-authoritative publishing rules (normative):**
- Nostr clients own the user's `npub` signer and therefore own `kind:10022` publication. Wallet applications are pseudonymous relative to `npub` and SHOULD NOT publish `kind:10022` on the user's behalf.
- Clients **MUST NEVER auto-publish `kind:10022`** — automatic publication on wallet pairing, modal open, config inspection, app start, or tip send is forbidden.
- Clients **MAY publish `kind:10022` only on explicit user-initiated action** (e.g., an explicit "publish / switch receiving wallet" confirmation). Before publishing, the client **MUST query live relay `kind:10022` state** for the user's `npub`:
  - If no live `kind:10022` exists, or its `pubkey` matches this wallet's `scruple_pubkey`, the client MAY publish after the user's explicit confirmation.
  - If live `kind:10022` has a **different `pubkey` lock key** (another wallet/device active on the same `npub`), the client **MUST warn of the cross-wallet lock-key mismatch** (showing both lock-key fingerprints) and require an explicit user decision before overwriting; it MUST NOT silently overwrite the other device's receive key.
  - When publishing, clients SHOULD include both their write relays and NIP-65 read relays (plus the ecosystem default relay) in `relay` tags and publish to relays where tippers can reach them.

Because `kind:10022` is a NIP-01 replaceable event per `npub` (`kind` `10000..19999`), only one wallet's lock key is active per `npub` at a time. `pubkey_prev` tags advertise retired lock keys, and tips locked to another device's active key MUST be claimed on that device (surfaced via `wrong_key`).

---

## 3. `get_ecash_balance`

**Params:** `{ federation_id?: string }` (optional 64-hex lowercase federation filter).

**Result (`EcashBalanceResult`):**

```ts
export interface EcashBalanceResult {
  total_spendable_grains: string;
  total_pending_grains: string;
  by_federation: Array<{
    federation_id: string;
    network?: string;
    gateway_urls?: string[];
    spendable_grains: string;
    pending_grains: string;
    unspent_notes?: number;
  }>;
}
```

---

## 4. `pay_ecash_tip`

Constructs a context-bound, **P2PK-locked** `scashA…` token for the recipient's `kind:10022` lock key. The client signs and publishes the resulting `kind:9322` event using the user's Nostr signer.

**Params (`PayEcashTipParams`):**

| Field | Type | Required | Rule |
|---|---|---|---|
| `idempotency_key` | string | Yes | Caller UUID; 7-day outbox dedupe. |
| `federation_id` | string (64-hex) | Yes | Federation MUST be joined locally (`UNSUPPORTED_MINT` otherwise, zero spend). |
| `recipient_scruple_pubkey` | string (166-hex) | Yes | Recipient SQIsign lock key from their `kind:10022` `pubkey` tag (`INVALID_SCRUPLE_PUBKEY` otherwise). |
| `recipient_nostr_pubkey` | string (64-hex) | Yes | Recipient Nostr pubkey (`p` tag). |
| `amount_grains` | string | Yes | Unsigned integer `> 0` and strictly `> swap_fee_grains`, `< 2^62` per note envelope. |
| `sender_nostr_pubkey` | string (64-hex) | **No** (optional) | On Relay SWC, **defaults to the wallet's NIP-47 connection/wallet pubkey** when omitted (or empty string). When provided, MUST be 64-hex and match the wallet pubkey (`UNAUTHORIZED` on mismatch). |
| `target_event_id` | string (64-hex) | No | Tipped event id (`e` tag and context binding). |
| `target_a_tag` | string | No | NIP-33 address coordinate (`a` tag context binding when supported). |
| `target_kind` | number | No | Target event kind (`k` tag, non-negative safe integer). |
| `memo` | string | No | Optional comment checked by wallet `memo-guard`. |

**Result (`PayEcashTipResult` / `EcashTipResult`):**

```ts
export interface EcashTipResult {
  idempotency_key: string;
  status: "ready" | "unsure" | "pending_approval";
  scash_token?: string;         // present when status === "ready"
  salt?: string;                // 64-hex blinding salt (caller/client context, never sent to mint)
  kind_9322_tags?: string[][];  // present when status === "ready"
}
```

### 4.1 `kind_9322_tags` Ownership and Shape

`kind_9322_tags` is the **complete canonical tag array** produced by the wallet's tag builder (byte-compatible with SIP-0002 `buildTipEventTags`):

Order: `["scash", token]`, optional `["salt", hex]` (64-hex lowercase), `["p", recipientNostrPubkey]`, **`["u", federationId, canonicalHttpsUrl]` (3-element)**, `["amount", grains]`, `["e", targetEventId]` (when `target_event_id` non-empty, trimmed lowercase), `["a", targetATag]` (when `target_a_tag` non-empty), `["k", String(target_kind)]` (when `target_kind` is provided).

- Clients MUST publish the wallet's `kind_9322_tags` **verbatim** (client-supplied human-readable comment goes only in event `.content`).
- Clients **MUST NOT** append duplicate `p` or `e` tags, and MUST **NOT** inject capital `P` tags (never emitted by canonical builders). Clients MAY defensively drop any non-standard `P` tag if recovering legacy stored outbox records.

**Crash safety & budget:**
1. Validate params, unlock state (`WALLET_LOCKED`), shared L1/eCash budget (`QUOTA_EXCEEDED`), and approval policy (`memo-guard`) before mint network calls.
2. Persist an `"unsure"` outbox reservation and conservative budget charge BEFORE contacting the federation.
3. On success persist locked token, `salt`, and `kind_9322_tags` under `idempotency_key` (7-day TTL) and return `status: "ready"`.
4. Unjoined mint failure marks record `"failed"`, refunds budget reservation, and throws `UNSUPPORTED_MINT`. Ambiguous transport/guardian failure keeps record `"unsure"` and throws `MINT_UNAVAILABLE` so retries reconcile via `lookup_ecash_payment` with the same `idempotency_key` rather than blind re-sending.

---

### 4.2 Symmetric `e`/`a` Context-Hash Binding (NIP-E2 Appendix D)

`pay_ecash_tip` context-hash computation **MUST** bind both target fields symmetrically into `computeTipContextHash` per NIP-E2 Appendix D, and emitted `kind_9322_tags` **MUST** carry the matching `e` and `a` tags:

- **Raw context-hash payload layout (byte-exact):**
  `UTF8("scruple-nostr-tip-v1") || sender32 || recipient32 || u32le(len(eBytes)) || eBytes || u32le(len(aBytes)) || aBytes`
  where `context_hash = BLAKE3(payload)` (32 bytes, lowercase hex). `sender32` and `recipient32` are the 32-byte binary pubkeys (`sender_nostr_pubkey` and `recipient_nostr_pubkey`, lowercased hex).
- **`e` component:** `(target_event_id ?? "").trim().toLowerCase()` UTF-8 bytes — identical to the value emitted in `["e", …]`.
- **`a` component:** **exact string bytes emitted in `["a", a]`** (coordinate such as `30311:<pubkey-hex>:<dTag>`; NOT lowercased). Wallets MUST pass the exact emitted `a` tag string into `computeTipContextHash` so hashed `a` bytes and tag bytes are identical. `target_a_tag` format: non-empty string, ≤ 200 characters, MUST NOT contain CR or LF.
- **`claim_ecash_tip` parameter symmetry:** `claim_ecash_tip` MUST accept and validate optional `target_event_id` (64-hex) and `target_a_tag` symmetrically. Wallets claiming via token-embedded note secrets and SQIsign lock key (`receive`) and clients deriving note secrets from `salt` + Appendix D context hash (`BLAKE3(UTF8("scruple-ecash-context-v1") || context_hash32 || u32le(noteIndex) || salt32)`) both depend on `pay_ecash_tip` binding `e` and `a` identically to its emitted tags. Omitting `a` from the hash while emitting `["a", …]` breaks strict context-secret derivation on receiving clients and is non-conformant.

### 4.3 Offline `TokenV1` Verification for Public Chat & Livestream Alerts

Nostr clients rendering public eCash tip alerts from `kind:9322` chat/stream events (never relaying or revealing raw `scash` codes) **MUST** validate alerts **offline** before display and **fail closed** on missing recipient configuration:

1. **Event & NIP-E2 tag checks:** `kind === 9322`, valid Nostr event signature, single `p` tag equal to the stream's host pubkey (including delegated-host `streamerPubkey` resolution where NIP-53 declares a host), matching stream coordinate `a` tag (`a` == stream coordinate), `u` tag 64-hex federation ID, and `amount` tag matching `/^(0|[1-9]\d*)$/` (no leading zeros) equal to the exact decoded note sum.
2. **TokenV1 structure (`scashA` = unpadded base64url of `payload || checksum`):** canonical unpadded base64url re-encoding check, 4-byte BLAKE3 checksum `BLAKE3(UTF8("scruple-ecash-token-v1") || payload)[0..4]` constant-time match, version `0x01`, `suite_id === 0x01` (`0x00` bearer suite rejected), `note_count` `1..256`, URL and memo varint lengths ≤ 256, each note `treeId < 2^32`, `leafIndex < 2^28`, `1 <= amount < 2^62`, flags bits 1–7 zero, canonical **minimal LEB128** (max 9 bytes; 9th byte continuation bit `0x80` clear; overlong zero-continuation groups rejected), `flags & 0x01` P2PK lock present with 175-byte lock descriptor starting `0x01` (`receiver_pk` = bytes 1..84), and **zero trailing bytes** after final note.
3. **Fail-closed host lock key & mint allowlist:** client **MUST** resolve host `kind:10022` (signature-verified) before rendering an alert; while host config is not yet loaded, events SHOULD be buffered in a small bounded per-stream map (with TTL and size cap) and re-validated once host `kind:10022` arrives (and dropped if host has no config). Every note's P2PK `receiver_pk` MUST equal host `kind:10022` `pubkey`, AND token `federationId` MUST equal `u` federation ID AND be listed among host `kind:10022` `mint` federation IDs. Any self-locked troll token or foreign federation ID is rejected without emitting an amount alert.
4. **Replay deduplication & safe rendering:** deduplicate alerts by **both** `kind:9322` `event.id` **and** token hash `BLAKE3(UTF8(scash))` (hex) per stream so re-posting one real token across many events cannot inflate alerts. Raw `scash` tokens MUST NEVER be rendered in DOM/UI (scrub any `scashA…` substrings pasted into `content`); stream header grain totals from other rails (e.g., L1 `kind:9323`) MUST NOT be incremented by unverified `kind:9322` claims.

---

## 5. `claim_ecash_tip`

Swaps and claims an inbound P2PK-locked `kind:9322` token into the wallet. Receiving requires **no approval popup and no spend-budget charge** while unlocked (`WALLET_LOCKED` when locked).

**Params (`ClaimEcashTipParams`):**

| Field | Type | Required | Rule |
|---|---|---|---|
| `event_id` | string (64-hex) | Yes | `kind:9322` event id — dedupe key per connection. |
| `scash_token` | string | Yes | `scashA…` token from `scash` tag (`INVALID_TOKEN` on bad prefix/padding/decode). |
| `federation_id` | string (64-hex) | Yes | From token / `u` tag. |
| `sender_nostr_pubkey` | string (64-hex) | Yes | Tip event author `ev.pubkey` (context hash binding). |
| `recipient_nostr_pubkey` | string (64-hex) | Yes | `p` tag pubkey. |
| `salt` | string (64-hex) | No | `salt` tag value. |
| `target_event_id` | string (64-hex) | No | `e` tag value (context hash). |
| `target_a_tag` | string | No | `a` tag value (context hash). |

**Result (`EcashClaimResult`):**

```ts
export type EcashClaimStatus =
  | "claimed"
  | "already_claimed"
  | "unmatched_mint"
  | "invalid_lock"
  | "wrong_key";             // canonical non-retryable wrong-wallet outcome (v0.4.2+)

export interface EcashClaimResult {
  status: EcashClaimStatus;
  claim_status?: EcashClaimStatus; // mirrors status on deterministic outcomes such as wrong_key
  federation_id?: string;
  amount_grains?: string;          // credited grains on claimed
  received_grains?: string;
}
```

### 5.1 Outcome & Error Semantics (normative)

| Outcome | Wire behavior | Outbox record (`claim`) | Client guidance |
|---|---|---|---|
| Claimed | Resolves `status: "claimed"` with `amount_grains` | `status: "ready"`, `claim_status: "claimed"` | Show claimed |
| Already claimed (`event_id` dedupe **or** mint `already spent` / `TOKEN_ALREADY_SPENT`) | Resolves cleanly (no exception) `{ status: "already_claimed", claim_status: "already_claimed" }` | `status: "ready"`, `claim_status: "already_claimed"` (existing local `"claimed"` row also kept on event dedupe) | **Non-retryable**: display `Already claimed`; dedupe repeated claims of same `event_id` locally without extra mint calls |
| Unjoined federation (`unmatched_mint`) | Resolves `status: "unmatched_mint"` with **zero outbound guardian HTTP** (zero-SSRF) | `status: "ready"` (`claim_status: "unmatched_mint"`) | Prompt to join mint; do not fetch token `url` |
| Wrong P2PK receiver key (locked to another device's key on same `npub`) | Resolves cleanly (no exception) `status: "wrong_key"`, `claim_status: "wrong_key"` | `status: "failed"`, `claim_status: "wrong_key"`, `last_error` set | **Non-retryable**: display `"Other wallet key"` — claim in that wallet; never surface `INVALID_TOKEN` |
| Guardian network/timeout/5xx/quorum outage | **Throws `MINT_UNAVAILABLE`** | `status: "unsure"`, `last_error` set | Retryable via `lookup_ecash_payment` / later retry; never `INVALID_TOKEN` |
| Malformed `scashA…` token (decode/checksum/structure failure) | **Throws `INVALID_TOKEN`** | `status: "failed"`, `last_error` set | Non-retryable token format error — `INVALID_TOKEN` is reserved strictly for malformed tokens |
| Other specific wallet errors (`WALLET_LOCKED`, etc.) | Original canonical error code thrown (never masked as `INVALID_TOKEN`) | `status: "failed"` | Render per canonical code |

`WRONG_RECEIVER_KEY` is also reserved in `SWC_DEFINED_ERROR_CODES` for transports/implementations that surface wrong-key as an error code rather than a result `status`; canonical `v0.4.2+` wallets return result `status: "wrong_key"`. Likewise `TOKEN_ALREADY_SPENT` remains registered in `SWC_DEFINED_ERROR_CODES` for general transport compatibility, but canonical `v0.4.4+` `claim_ecash_tip` **MUST** surface mint already-spent / `TOKEN_ALREADY_SPENT` outcomes as the non-throwing result `status: "already_claimed"` rather than throwing or mapping to `INVALID_TOKEN`. (Reference wallets may also return structured `wrong_key` / `already_claimed` without throwing on any path.)

---

## 6. `lookup_ecash_payment`

**Params:** `{ idempotency_key: string }` (for claims, records with `idempotency_key = "claim:<event_id>"` are looked up by their stored key or `event_id` in platform UIs).

**Result (`LookupEcashPaymentResult` / `EcashLookupResult`):**

```ts
export interface EcashLookupResult {
  idempotency_key: string;
  status: "pending_approval" | "unsure" | "ready" | "failed";
  amount_grains?: string;
  federation_id?: string;
  scash_token?: string;
  salt?: string;
  kind_9322_tags?: string[][];
  claim_status?: EcashClaimStatus;
  event_id?: string;
}
```

- Outbox records are scoped per `client_pubkey` (`"ui"` or NIP-47 client pubkey) and TTL-expire after **7 days** (`ECASH_OUTBOX_TTL_MS = 604,800,000`). Expired lookups throw `OTHER` ("expired").
- On `"unsure"` tip records, wallets MAY attempt background `recoverPending` reconciliation before returning the record. Client can resume from returned `scash_token` + `kind_9322_tags` without re-minting.

---

## 7. Error Code Summary (eCash additions)

Canonical codes in `SWC_DEFINED_ERROR_CODES` (alongside NIP-47 core codes):

`UNSUPPORTED_MINT`, `INVALID_SCRUPLE_PUBKEY`, `INVALID_TOKEN`, `TOKEN_ALREADY_SPENT` (registered; on canonical `claim_ecash_tip` mapped to non-throwing result `already_claimed` per §5.1), `MINT_UNAVAILABLE`, `WRONG_RECEIVER_KEY` (registered companion to non-throwing result `status: "wrong_key"`).

Strict separation: `UNSUPPORTED_MINT` = wallet has not joined the requested federation (`pay_ecash_tip` throws with budget refund; `claim_ecash_tip` returns result `status: "unmatched_mint"`); `MINT_UNAVAILABLE` = joined federation guardian network/quorum/timeout outage (retryable).

---

## 8. §6.3 NIP-78 Encrypted Slot Backup Wire Contract (`kind: 30078`)

### 8.1 Event Envelope and Keys

The `scruple-ecash-backup` NIP-78 format stores an **encrypted wallet-state bundle** (distinct from legacy mnemonic-only phrase backups under bare `d="scruple-ecash-backup"`). Note: `"scrapper-ecash-backup"` (the `app` JSON field literal) and `"scruple-ecash-backup:<slot>"` (the `d` tag literal) are fixed **on-wire protocol identifiers** kept byte-exact for cross-wallet wire compatibility; they are format constants, not vendor branding.

- **Kind:** `30078` (NIP-78 parameterized-replaceable).
- **Tags:** exactly `[["d", "scruple-ecash-backup:<slot>"], ["encryption", "nip44"]]` where `<slot>` is the non-negative decimal slot index (`0` for root Slot 0 phrase wallet; SIP-0003 sub-seed index for device slots).
- **Pseudonymous vault-derived signing & encryption key (secp256k1):**
  `backupSk = BLAKE3( UTF8("scruple-ecash-backup-nostr-v1") || vaultKey[0..32] )` (32-byte digest is a secp256k1 scalar). Event `pubkey` and signature are under `backupSk` (never the user's Nostr `npub` and never the wallet's L1 pubkey), and content is NIP-44 **v2 encrypt-to-self** (`getConversationKey(backupSk, pubkey(backupSk))`). Events are addressed by `(authors=[pubkey(backupSk)], #d=["scruple-ecash-backup:<slot>"], kinds=[30078])` — completely isolated from other wallets sharing the user's `npub`.
- **Bare legacy `d` rule:** bare `d="scruple-ecash-backup"` (wisp mnemonic-only backups) MUST NEVER be parsed or imported as a `scruple-ecash-backup` snapshot bundle, and clients MUST NEVER publish a snapshot bundle under bare `d`. Bare tag import for legacy phrase strings is strictly separate.

### 8.2 Plaintext Size Hard Cap (NIP-44 v2 Standard Only)

Standard NIP-44 v2 plaintext length MUST satisfy **`1 <= plaintextBytes <= 65,535`** (`0x02` version header with 2-byte big-endian length).

- **`enc: "gzip-v1"` backups MUST keep plaintext strictly `< 65,535` bytes** (`plaintextBytes < 65535` is a hard pre-encryption error), with target **`< 60,000` bytes** on typical mainnet wallets.
- Implementations using `nostr-tools` MUST NOT emit `2.27.0`+ non-standard extended-length NIP-44 headers for backups (verify first byte of decoded event content payload is `0x02`).

### 8.3 Compressed Payload (`enc: "gzip-v1"`)

The NIP-44 encrypted plaintext is UTF-8 JSON of this outer wire envelope:

```json
{
  "v": 1,
  "app": "scrapper-ecash-backup",
  "network": "mainnet",
  "slot": 0,
  "revision": 4,
  "updatedAt": 1798800000000,
  "enc": "gzip-v1",
  "data": "<base64 gzip(JSON UTF-8 of inner bundle)>"
}
```

`data` is the base64-encoded gzip stream of UTF-8 JSON of the **inner bundle**:

```json
{
  "snapshot": "<SnapshotStorage.export() JSON string with ONLY pool caches stripped>",
  "pendingDeposits": [ { "quote_id": "mlq_...", "federation_id": "...", "deposit_address": "xsl1...", "txid": "...", "amount_grains": "5000", "created_at": 1798800000000 } ],
  "outbox": [ { "idempotency_key": "...", "kind": "tip", "status": "ready", "amount_grains": "5000", "federation_id": "...", "created_at": 1798800000000, "scash_token": "scashA..." } ]
}
```

**Cache stripping rule (relay copy ONLY):** inside `snapshot` (`SnapshotStorage.export()` = JSON array of `[key, innerJsonString]` tuples), for each `s = JSON.parse(innerJsonString)` and each `rec` in `s.federations`, implementations SHOULD strip re-fetchable vault address-pool caches `rec.info.custody.hot_pool_addrs` and `rec.info.custody.cold_vault_addrs` (set to `[]`) before compressing — on mainnet Grownostr those two arrays alone are ~152 KB (~85% of a ~181 KB snapshot) while `custody.guardians` ML-DSA-65 public keys, notes, `noteCounters`, `pendingMintQuotes` (including `claimKeyIndex`), `pendingMelts`, and `htlcSecrets` MUST be preserved intact. Local on-device snapshots MUST NOT be stripped. On restore, wallets MAY re-fetch fresh `info` via `syncFederation` per federation (`< 4s`/network failure best-effort, never failing restore if guardians are offline).

After gunzip and JSON parse, receivers reconstruct the logical `EcashBackupPayloadV1` `{ v: 1, app: "scrapper-ecash-backup", network, slot, revision, updatedAt, snapshot, pendingDeposits, outbox }`.

**Backward compatibility:** uncompressed `v: 1` plaintexts that carry `snapshot` (string), `pendingDeposits`, and `outbox` directly (no `enc` or unrecognized `enc` absent) MUST still decrypt and validate under the same checks.

### 8.4 Validation, Anti-Rollback & Restore Merge Rules

A receiver MUST reject a backup event unless all hold:
1. `evt.kind === 30078` and `evt.pubkey` equals `pubkey(backupSk)` for the expected `vaultKey`.
2. `verifyEvent(evt)` signature is valid, `d` tag parses via strict slot parser to `expectedSlot` (`"scruple-ecash-backup:<slot>"` — bare `d` or wrong slot throws/rejects), and `encryption` tag is `"nip44"` (or legacy `"nip44_v2"`).
3. NIP-44 v2 decrypts to `v === 1` and `app === "scrapper-ecash-backup"`, with `payload.slot === expectedSlot`, `payload.network.toLowerCase() === expectedNetwork.toLowerCase()`, integer `revision >= 1`, and non-empty string `snapshot`.

**Monotonic anti-rollback & manual re-apply:** wallets persist per-slot `lastRevision` (default `0`). On automatic/incremental sync, among verified candidates choose highest `revision` **strictly greater than** `lastRevision` (returns no candidate / `"up_to_date"` when `best.revision <= lastRevision`). On an **explicit user-initiated manual restore** with confirmation, wallets MAY allow re-applying `revision >= lastRevision` on the same device; in all cases after a successful restore `lastRevision` MUST remain monotonic: `lastRevision = max(previousLastRevision, appliedRevision)`.

**Restore merge (never lose local tokens):** union `outbox` by `idempotency_key` with **local entries winning on overlap** (local unclaimed tokens never clobbered); union `pendingDeposits` by `quote_id` with local winning. `snapshot` restore swaps wallet state atomically (failed load never leaves half-imported in-memory storage). Relay backup is **opt-in only** (`ecashRelayBackupEnabled` default `false`); wallets MUST make zero relay backup push/auto-backup connections while disabled or locked, and performing an explicit one-time user restore MUST NOT silently enable auto-backup. Scheduled auto-backup jobs MUST be slot-bound (a timer armed for slot `N` MUST NOT run against another active slot after a slot switch) and cancelled on slot switch.

**Counter-safe restore reconciliation:** restoring any older snapshot (local encrypted file or relay backup) can regress local `noteCounters` below indices already used on-mint. Wallets **MUST NOT silently overwrite non-empty local notes/counters without explicit user confirmation**, **SHOULD** immediately run a mint seed/counter scan (`restoreFromSeed`) after restore to advance counters past mint-known used indices and recover newer unspent notes, and if online counter reconciliation fails or cannot complete, **MUST** persist a slot-scoped `needsCounterSync` flag and block new mints/spends until online sync succeeds or the user explicitly overrides after warning. Any manual restore file parser **MUST** bound untrusted input size (e.g., ≤ 5 MiB) and KDF work factor before key derivation to prevent client OOM/freeze.

---

## Optional Browser Provider (`window.scruple`) eCash Extension

### 1. Version Scope & Transport Baseline
* **`v0.4.x` (including `v0.4.4`) — L1-Only:** In-page `window.scruple` providers are **Layer 1 only** (`getInfo`, `getBalance`, `getBudget`, `payScruple`, `lookupPayment`, `makeScrupleAddress`). All `scruple_ecash` operations MUST run over Relay SWC (`nostr+walletconnect://`). Web clients MUST NOT assume eCash methods exist on `window.scruple` in `v0.4.x`.
* **`v0.5.0+` — Optional In-Page eCash:** Browser extensions MAY expose the 5 `scruple_ecash` methods on `window.scruple` to eliminate relay latency and prevent XSS exfiltration of `nostr+walletconnect://` pairing URIs. Support is optional; Relay SWC remains the canonical cross-device transport.

### 2. Optional Provider Methods (`v0.5.0+`)
| `window.scruple` Method | Relay SWC Equivalent | Purpose |
| :--- | :--- | :--- |
| `getEcashInfo()` | `get_ecash_info` | Return receive pubkey, `prev_pubkeys`, joined federations, and canonical SIP-0002 `kind_10022_tags` (Model A). |
| `getEcashBalance(params?)` | `get_ecash_balance` | Return spendable eCash balance (total or per `federation_id`). |
| `payEcashTip(params)` | `pay_ecash_tip` | Mint a P2PK-locked note tip and return the complete canonical `kind_9322_tags` array. |
| `claimEcashTip(params)` | `claim_ecash_tip` | Verify and claim an inbound P2PK-locked `kind: 9322` token into the wallet. |
| `lookupEcashPayment(params)` | `lookup_ecash_payment` | Reconcile an in-flight or previously submitted tip by `idempotency_key` / `event_id`. |

Request/response schemas and canonical error codes (`UNSUPPORTED_MINT`, `MINT_UNAVAILABLE`, `INVALID_TOKEN`, `QUOTA_EXCEEDED`, `UNAUTHORIZED` (with non-throwing result statuses `wrong_key` / `already_claimed` matching Relay SWC)) MUST match the Relay SWC specification verbatim.

### 3. Mandatory Security Guardrails
1. **Zero-Leak Discovery & Lazy Initialization:** Providers MUST NOT advertise `"scruple_ecash"`, reveal whether eCash is enabled, or enumerate joined federations to unapproved origins. `"scruple_ecash"` MUST only appear in `getInfo().extensions` *after* the user grants explicit origin permission. Providers SHOULD NOT initialize eCash WASM or spawn background eCash workers until an approved origin invokes an eCash method.
2. **Per-Origin Virtual Budgets & Instant-Finality Caps:** Because eCash tips settle instantaneously with no mempool cancel window, each approved origin MUST have its own isolated eCash spend budget (separate from its L1 budget). Newly approved origins MUST default to interactive confirmation (detached approval prompt) for every `payEcashTip` call until the user explicitly configures a capped auto-approve allowance.
3. **P2PK-Only Enforcement (No Bearer Minting):** `payEcashTip` MUST validate that `recipient_scruple_pubkey` is a valid 166-hex SQIsign public key (from the recipient's `kind: 10022` config) and lock emitted tokens strictly to that key. In-page providers MUST NOT expose unlocked bearer (`scashA…`) minting or raw token export, preventing a compromised page from sweeping funds.
4. **Rate-Limited, Joined-Mint-Only `claimEcashTip`:** Providers MUST reject tokens targeting unjoined federations locally with `UNSUPPORTED_MINT` and zero outbound HTTP requests (preventing SSRF and mint probing). Providers MUST enforce per-origin concurrency and rate limits on `claimEcashTip` to prevent background worker and guardian DoS.
5. **Origin-Bound Auth (Decoupled from NIP-47 `sender_nostr_pubkey`):** Because `window.scruple` calls do not carry a NIP-47 envelope, providers MUST authenticate requests via browser-enforced `sender.origin` mapped to an internal origin grant and budget record rather than requiring `sender_nostr_pubkey` to match a NIP-47 wallet pubkey. `sender_nostr_pubkey` MAY be omitted by in-page callers.

### 4. Client Discovery Rule
Web clients (e.g., `swc-discovery.ts`) SHOULD probe in-page eCash only after origin connection:
1. Check `typeof window.scruple?.payEcashTip === "function"` **and** `info.extensions.includes("scruple_ecash")`.
2. If both are true, route the 5 eCash calls through `window.scruple` and skip storing a Relay SWC secret in web storage for desktop sessions.
3. Otherwise (including all `v0.4.x` extensions), fall back transparently to Relay SWC (`nostr+walletconnect://`).
