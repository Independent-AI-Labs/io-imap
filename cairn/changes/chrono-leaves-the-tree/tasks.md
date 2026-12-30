---
cairn: tasks
change: chrono-leaves-the-tree
---

# Tasks

- [x] Cargo.toml, fuzz/Cargo.toml: drop chrono, patch imap-codec to the fork by exact commit
- [x] src/rfc5256/sort.rs: read the `Date:` header with mime-rs, compare Unix seconds
- [x] src/rfc5256/sort.rs: test the obsolete, zoneless and impossible dates
- [x] deny.toml: drop both ignores
- [x] Lockfiles free of chrono, OSV scan clean without suppressions
- [x] CHANGELOG, spec, log, land
