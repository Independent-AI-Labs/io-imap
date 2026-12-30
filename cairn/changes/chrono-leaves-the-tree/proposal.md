---
cairn: change
id: chrono-leaves-the-tree
status: landed
created: 2026-12-30
---

# chrono leaves the tree

## Why

chrono is unmaintained (RUSTSEC-2026-0543) and no release fixes it. It reaches this crate twice: directly, to read the `Date:` header of the client-side sort, and through imap-types, whose date types wrapped it. The advisory was ignored in deny.toml. An ignore hides the finding and fixes nothing.

## What

- imap-codec is patched to the Independent-AI-Labs fork, by exact commit, where imap-codec and imap-types hold their own date fields.
- `date_sort_key` reads the header with mime-rs, already a dependency, and compares Unix seconds.
- The chrono ignore leaves deny.toml. So does the rsa one (RUSTSEC-2023-0071), which the locked rsa 0.10.0 no longer matches.
- The fuzz crate takes io-sasl from crates.io: its patch pointed at a sibling checkout, and 0.3.0 is released.

## Decisions

- **mime-rs rather than jiff.** It is here already and reads the obsolete forms of RFC 5322 section 4.3.
- **A missing zone reads as UTC.** chrono refused such a date and the message sorted at its arrival. The sent date, off by the zone at most, is closer to what RFC 5256 asks.
- Breaking: the date types are re-exported by `types`, and their chrono conversions are gone.
