---
cairn: log
change: chrono-leaves-the-tree
landed: 2026-12-30
---

# chrono leaves the tree

chrono is unmaintained (RUSTSEC-2026-0543). It is gone from both lockfiles, and deny.toml ignores no advisory any more.

imap-codec is patched to https://github.com/Independent-AI-Labs/imap-codec at 828ab176bb2f822512b3364fc386de7c2e684c5a, whose date types hold their own fields. The client-side sort reads the `Date:` header with mime-rs and compares Unix seconds. serde_json is updated past its advisories. The fuzz crate takes io-sasl from crates.io, its sibling path being absent from a plain clone.

Breaking: `types::datetime` no longer converts from and to chrono types. Consumers repeat the patch, which Cargo reads from the root manifest only.

Capabilities moved: message-sort (requirement "The client-side sort follows RFC 5256" modified: a missing zone reads as UTC, scenario "Missing zone" added).

Verified: with every feature but `vendored`, clippy on all targets with `-D warnings` is clean and the tests pass (363 unit, 37 integration, 48 doc tests, 10 live tests ignored). The builds without default features, with `client` alone and with `server` alone pass, and the fuzz crate checks. The offline OSV scan finds nothing, without suppressions. Not verified: the `vendored` feature, whose OpenSSL source build fails on this host, and any live server.
