# Durable-work selection and integrity

SQLite and MySQL select durable work through minimal queryable projections
beside serialized authoritative records. The record and projection update
atomically. A selected candidate is decoded and checked against its projection
in a consistent database view before claim or return. Projections contain only
eligibility, ordering, and integrity facts—not application payloads, detailed
diagnostics, outcomes, or lease identities/generations. The active-reservation
relationship remains authoritative; no duplicate active flag is introduced.
See [ADR 0014](../adr/0014-indexed-durable-work-selection.md).

## Observable selection

- **Hooks:** claim the first eligible active execution by full-ID byte order.
  A started hook is not claimable merely because its lease expires; normal
  unknown-outcome recovery applies. Attempt and deadline policy is checked
  when the hook starts.
- **Timers:** claim the earliest eligible deadline, breaking ties by full-ID
  byte order.
- **Notifications:** claim the first eligible execution by full-ID byte order,
  preserving completion, due-time, lease, compatibility, and attempt rules.
- **Pending inputs:** return every pending input for the exact, case-sensitive
  channel in full-ID byte order, without an implicit limit.
- Work becomes due and leases become reclaimable at equality. Claims remain
  atomic and fenced; at-least-once delivery remains the guarantee.

IDs for executions, timers, and inputs are nonempty valid UTF-8 of at most 256
bytes. Their bytes are preserved exactly: comparisons are case-sensitive and
do not normalize Unicode. This limit does not apply to channels, entity IDs,
operation keys, or unrelated identifiers. Incompatible existing adapter
schemas fail closed without automatic migration or rewriting. Missing,
malformed, unrepresentable, or record-disagreeing required metadata fails
visibly; it is not treated as ineligible, silently repaired, or hidden by a
scan fallback.

## Integrity boundaries

Projection corruption can hide eligible work, change the globally first or
earliest selection, or make a successful pending-input listing incomplete.
Candidate validation cannot detect rows excluded by SQL filters. This design
does not promise complete discovery or a current global integrity snapshot
when projections are corrupt.

Consistency sweeps are optional. A completed sweep reports only the records
within its inspected coverage; it does not prove that hidden corruption is
absent and is not required for ordinary readiness. Failures or stalls of
configured checks remain observable.

Detected record/projection disagreement fails the detecting operation and
creates an Integrity finding. Quarantine is limited to the smallest safely
identified work or execution scope and follows trusted dependency edges.
Independently validated work may continue; when a locator or dependency cannot
be trusted, the affected operation fails visibly at the broadest scope that
could be affected. A quarantined input that may match a requested channel
causes an explicit incomplete-list error; an unknown channel blocks all
channel listings.

Only authorized maintenance may inspect, repair, audit, and clear findings.
Unreadable authority is not silently rewritten, deleted, or retried as normal
work; restoration requires trusted evidence and existing recovery/fencing
rules. See the [runtime integrity guidance](../agents/fsm-runtime/lifecycle.md#durable-storage-and-integrity)
and the resolved [selection handoff](https://github.com/reinaldoborges/rff-home/issues/63).
