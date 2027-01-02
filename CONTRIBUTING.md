# Contributing to the SWC specification

This repository holds the specification text only (no implementation code).
Changes may touch `SPEC-SWC-SCRAPS.md`, `SPEC-SWC-ECASH.md`, `README.md`,
`CHANGELOG.md`, `CONTRIBUTING.md`, or `test-vectors/`.

## Process

1. Open an issue describing the problem or proposal. Cite the section number
   (e.g. "2.4 `pay_scruple`", "1.3 rule 4").
2. Proposed edits should keep normative keywords uppercase (`MUST`, `MUST NOT`,
   `SHOULD`, `MAY`) and preserve the existing wire-schema style (JSON examples
   with RFC-3339/unix timestamps, tag tables with a Required column, base-10
   string amounts in **grains**).
3. Any edit that changes a tag, method name, parameter, result field, status
   value or error code **MUST**:
   - update every matching example in the same file;
   - add a `CHANGELOG.md` entry describing old → new and whether old clients
     break;
   - state whether the change is a wire-schema version bump candidate.
4. Do not put private infrastructure, personal identifiers, credentials or
   hosts in the text. Use the reserved example names:
   - wallet alias: `Example Scruple Wallet`
   - client examples: `Nostr web client` / `Nostr client`
   - address placeholder: `xsl1...`
   - example amount: `"100000000"` grains (1 XSL)
5. Every PR must pass the kind/tag consistency check recorded in the
   `CHANGELOG.md` entry (kind numbers and tag names must appear identically in
   prose, tables and JSON).

## Licensing

By contributing you agree your contribution is released under CC0-1.0
(public domain dedication), the same license as this repository.

## Implementations

Reference implementations live in their own repositories and are licensed
separately by their authors. This repository accepts specification and test-vector
text under CC0-1.0 only (no implementation code).
