---
cairn: delta
change: chrono-leaves-the-tree
---

# Delta

## ADDED Requirements

None.

## MODIFIED Requirements

### Requirement: The client-side sort follows RFC 5256

(message-sort) The `DATE` key is the `Date:` instant, its day-of-week ignored (RFC 5322 section 3.3) and a missing zone read as UTC, or, when it cannot be parsed, the internal date. The rest of the requirement is unchanged.

#### Scenario: Missing zone

- **WHEN** the client-side sort reads the `DATE` key of a message dated `Wed, 11 Nov 2026 06:00:00`
- **THEN** the key is that of `Wed, 11 Nov 2026 06:00:00 +0000`

## REMOVED Requirements

None.
