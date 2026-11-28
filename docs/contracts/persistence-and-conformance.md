# Persistence and conformance contract

## Persistence, compatibility, and migration

- Fresh SQLite and MySQL stores provide independently queryable durable
  Continuation and operation records, indexed identities, transactional
  uniqueness and fenced updates, safe evidence, and history. Both adapters
  enforce identical non-lossy identity semantics regardless of collation or
  index limits; digest indexes must verify the full identity. Atomically gate
  transition terminal outcomes against concurrent tracked-operation starts.
- Structural schema versions are distinct from machine/operation behavior,
  semantic comparison, result codec, and evidence versions. Unsupported
  structural schemas fail initialization without writes. Isolate an individual
  unreadable or incompatible new record only when identity and scan position
  remain safe; otherwise fail the affected scan rather than skip it. Preserve
  existing transition-record compatibility guarantees.
- Retain identities, decisions, results, evidence, and control history with
  transition history without automatic expiry. Host-owned immutable references
  remain verifiable and accessible for replay. No migration or backfill of
  existing SQLite/MySQL data is required; reject incompatible existing stores
  without deleting or rewriting their data.
- Preserve the existing authorized, audited per-execution behavior migration
  before durable work success. Atomically fence runtime claims and persist the
  migrated snapshot, preserved operation bindings, and migration receipt. The
  host separately coordinates domain-store cutover.
- Migration preserves eligibility, policy meaning, identities, operation
  behavior/input/provider/result bindings, evidence, prerequisites, attempts,
  deadlines, and control history. The destination must prove compatibility or
  migration blocks. Unknown or in-flight operations may survive only if their
  original bindings and evidence remain usable for reconciliation and stale
  reports are fenced; migration does not stop an external call.
- A transition accepted on machine v1 and migrated to v2 before commit keeps
  the v1 Continuation behavior and policy pinned at acceptance. Validate that
  the destination state can honor them. Migration of pending post-commit
  Continuations remains deferred.

Decision: [versioning and persistence](https://github.com/reinaldoborges/rff-home/issues/39#issuecomment-7109201006).

## Host scenario and conformance

The runnable host models one recurring plan per entity. It commits
`AwaitingApproval`, accepts typed manual approval to commit `Due`, then uses
Continuations for `Due → PaymentCaptured → Renewed`. The `PaymentCaptured`
target hook charges a durable fake provider before commit. The host owns
plan-period deduplication, revision fencing, policies, authorization, and
recovery. Exercise lost responses, late calls and intervention, plus a
pre-commit failure followed by a separately keyed tracked refund. The original
committed state is not automatically undone.

Run shared conformance and real-process restart tests on fresh SQLite and real
MySQL, including shared and separate stores, origin races, unknown effects,
control and authorization races, compatibility, and migration. Exercise both
host-owned batch progress within one transition and host fan-out to one entity
per record. No framework batch scheduler is implied. Report unavailable MySQL
checks as unverified, not passed.

Decision: [host integration scenario](https://github.com/reinaldoborges/rff-home/issues/40#issuecomment-7109366744).
